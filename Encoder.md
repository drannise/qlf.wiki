package qlf;

import qlf.Util.TYPE;

import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.charset.Charset;
import java.util.HashMap;
import java.util.Map;

/**
 * Created by drannise on 15/11/15
 *
 * Field encoding scheme:
 *      mask - byte indicating presence of each field in a record, 8 bits for 8 fields;
 *          mask's bits are set depending on whether a respective value is identical to the previous one; mandatory;
 *      price precision - amount of digits after the dot, first 4 bits of 1 byte; the last 4 bits show the real type of the price; depends on mask's last bit;
 *      price converted to a BSIL (byte/short/int/long); the type is recorded in the above precision field's upper 4 bits; depends on mask's last bit
 *      exchange, side and condition are encoded into 1 byte using the following distribution:
 *          exchange - first 2 bits (4 values at most)
 *          side - next 3 bits (as it has fixed 5 values)
 *          condition - next 2 bits (4 values)
 *          We still have 1 bit which can go to either exchange or condition, whichever would need it; the value is set if present in the above mask
 *      type information for 4 following fields - 1 byte, mandatory;
 *          each of the following fields is assigned 2 bits; possible values for the types - 0 (BYTE), 1 (SHORT), 2 (INT), 4 (LONG)
 *      symbol encoded to a BSIL - beginning from 1 upwards; encoding is a simple mapping;  all mappings are later encoded to a meta section
 *      sendtime, recvtime, size are just BSIL values (or, more precisely, byte/short/int/long values)
 */
public class EbatEncoder implements Encoder {
    // map from symbols to their codes
    private final Map<String, Short> symbolsMap = new HashMap<>();
    private short nextFreeSymbolCode = 1;

    private int prevPrice;
    private byte prevPrecision;
    private byte prevXchSideCond;
    private short prevSymbolCode;
    private long prevSendTime;
    private long prevSize;

    private long msgCount = 0;

    @Override
    public void encodeLine(String line, ByteBuffer buffer) {
        String[] parts = line.split(",");
        if (parts.length != 8) {
            System.out.println("invalid line in input: " + line);
            return;
        }

        int price = Util.packPrice(parts[6]);
        byte precision = Util.packPricePrecision(parts[6]);

        byte xchSideCond = Util.packXchSideCond(parts[1], parts[2], parts[3]);

        short symbolCode = encodeSymbol(parts[0]);

        long sendTime = Long.parseLong(parts[4]);
        long recvTime = Long.parseLong(parts[5]);
        short size = Short.parseShort(parts[7]);

        // types byte for price, symbol, sendtime, recvtime and size
        TYPE priceType = Util.type(price);
        TYPE symbolCodeType = Util.type(symbolCode);
        TYPE sendTimeType = Util.type(sendTime);
        TYPE recvTimeType = Util.type(recvTime);
        TYPE sizeType = Util.type(size);

        // pack price type into the higher half of price precision's byte
        precision = Util.packType(precision, priceType, 4);

        // byte indicating presence of each field in a record, 8 bits for 8 fields
        byte mask = 0;
        if (price != prevPrice || precision != prevPrecision) {
            mask = Util.setBit(mask, Util.BYTE_POS_PRICE);
            prevPrice = price; prevPrecision = precision;
        }
        if (xchSideCond != prevXchSideCond) {
            mask = Util.setBit(mask, Util.BYTE_POS_XSC);
            prevXchSideCond = xchSideCond;
        }
        if (symbolCode != prevSymbolCode) {
            mask = Util.setBit(mask, Util.BYTE_POS_SYMBOL);
            prevSymbolCode = symbolCode;
        }
        if (sendTime != prevSendTime) {
            mask = Util.setBit(mask, Util.BYTE_POS_SENDTIME);
            prevSendTime = sendTime;
        }
        if (recvTime != sendTime)
            mask = Util.setBit(mask, Util.BYTE_POS_RECVTIME);
        if (size != prevSize) {
            mask = Util.setBit(mask, Util.BYTE_POS_SIZE);
            prevSize = size;
        }

        byte types = Util.packType((byte)0, symbolCodeType, 0);
        types = Util.packType(types, sendTimeType, 2);
        types = Util.packType(types, recvTimeType, 4);
        types = Util.packType(types, sizeType, 6);

        // put all to buffer
        buffer.clear();

        buffer.put(mask);
        if (Util.bitSet(mask, Util.BYTE_POS_PRICE)) {
            buffer.put(precision);
            putSmart(price, buffer);
        }
        if (Util.bitSet(mask, Util.BYTE_POS_XSC)) buffer.put(xchSideCond);
        buffer.put(types);
        if (Util.bitSet(mask, Util.BYTE_POS_SYMBOL)) putSmart(symbolCode, buffer);
        if (Util.bitSet(mask, Util.BYTE_POS_SENDTIME)) putSmart(sendTime, buffer);
        if (Util.bitSet(mask, Util.BYTE_POS_RECVTIME)) putSmart(recvTime, buffer);
        if (Util.bitSet(mask, Util.BYTE_POS_SIZE)) putSmart(size, buffer);

        buffer.flip();

        msgCount++;
    }

    @Override
    public void encodeMeta(FileChannel channel) throws IOException {
        // approx. meta size (just to allocate a large enough buffer)
        //      = message count (long) + dictionary char array sizes + symbol sizes + symbol count (int)
        int metaSize = 8 + 2 * (Util.EXCHANGES.length + Util.SIDES.length + Util.CONDITIONS.length)
                + symbolsMap.keySet().stream().mapToInt(s -> s.length() * 2 + 3).sum() + 4;
        ByteBuffer buffer = ByteBuffer.allocate(metaSize);

        buffer.putLong(msgCount);   // total message count

        // encode exchange, side and condition dictionaries
        for (char ex: Util.EXCHANGES)
            buffer.putChar(ex);
        for (char s: Util.SIDES)
            buffer.putChar(s);
        for (char c: Util.CONDITIONS)
            buffer.putChar(c);

        int symCount = 0;
        for (String symbol: symbolsMap.keySet()) {
            byte[] sbytes = symbol.getBytes(Charset.forName(Util.ENC));
            buffer.putShort(symbolsMap.get(symbol));    // symbol code
            buffer.put((byte) sbytes.length);           // symbol byte size
            buffer.put(sbytes);                         // symbol bytes
            symCount += (sbytes.length + 3);   // short + 1-byte length of a symbol + symbol bytes count
        }
        buffer.putInt(symCount);

        buffer.flip();
        channel.write(buffer);
    }

    /**
     * PRIVATE HELPER METHODS
     */

    private short encodeSymbol(String symbol) {
        short symbolCode = nextFreeSymbolCode;
        if (symbolsMap.containsKey(symbol))
            symbolCode = symbolsMap.get(symbol);
        else
            symbolsMap.put(symbol, nextFreeSymbolCode++);
        return symbolCode;
    }

    // chooses appropriate buffer method (put/putChar/putInt/putLong) depending on value size
    private void putSmart(long val, ByteBuffer bb) {
        switch (Util.type(val)) {
            case BYTE:
                bb.put((byte)val);
                break;
            case SHORT:
                bb.putShort((short) val);
                break;
            case INT:
                bb.putInt((int) val);
                break;
            default:
                bb.putLong(val);
        }
    }
}