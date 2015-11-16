package qlf;

import qlf.Util.TYPE;

import java.nio.ByteBuffer;
import java.nio.charset.Charset;
import java.util.HashMap;
import java.util.Map;

/**
 * Created by drannise on 15/11/15
 */
public class EbatEncoder implements Encoder {
    // map from symbols to their codes
    private final Map<String, Short> symbolsMap = new HashMap<>();
    private short nextFreeSymbolCode = 1;

    private long lastPrice = -1;
    private short lastSymbolCode = -1;
    private long lastSendTime = -1;
    private long lastSize = -1;

    private long msgCount = 0;

    @Override
    public void encodeLine(String line, ByteBuffer buffer) {
        String[] parts = line.split(",");
        if (parts.length != 8) {
            System.out.println("invalid line in input: " + line);
            return;
        }

        buffer.clear();

        // price and exchange|side|condition first as they are fixed length (int and byte)
        int price = Util.packPrice(parts[6]);
        boolean priceSame = (price == lastPrice);
        if (!priceSame)
            lastPrice = price;
        putIfNotSame(price, priceSame, buffer);

        buffer.put(Util.packXchSideCond(parts[1], parts[2], parts[3]));

        // variable-length fields next
        short symbolCode = parseSymbol(parts[0]);
        boolean codeSame = (symbolCode == lastSymbolCode);
        if (!codeSame)
            lastSymbolCode = symbolCode;

        putIfNotSame(symbolCode, codeSame, buffer);

        long sendTime = Long.parseLong(parts[4]);
        long recvTime = Long.parseLong(parts[5]);
        long size = Long.parseLong(parts[7]);

        // types byte for symbol, sendtime, recvtime and size
        TYPE sendTimeType = type(sendTime);
        TYPE recvTimeType = type(recvTime);
        TYPE priceType = type(price);
        TYPE sizeType = type(size);

        boolean sendSame = (sendTime == lastSendTime);
        boolean recvSame = (recvTime == sendTime);
        boolean sizeSame = (size == lastSize);

        if (sendSame) sendTimeType = TYPE.BYTE; else lastSendTime = sendTime;
        if (recvSame) recvTimeType = TYPE.BYTE;
        if (sizeSame) sizeType = TYPE.BYTE; else lastSize = size;

        byte types = packType(Util.SPECIAL_BYTE, sendTimeType, 0);
        types = packType(types, recvTimeType, 2);
        types = packType(types, priceType, 4);
        types = packType(types, sizeType, 6);
        buffer.put(types);

        putIfNotSame(sendTime, sendSame, buffer);
        putIfNotSame(recvTime, recvSame, buffer);
        putIfNotSame(size, sizeSame, buffer);

        buffer.flip();

        msgCount++;
    }

    @Override
    public void encodeMeta(ByteBuffer buffer) {
        buffer.clear();

        buffer.putLong(msgCount);   // total message count

        // encode exchange, side and condition dictionaries
        for (char ex: Util.EXCHANGES)
            buffer.putChar(ex);
        for (char s: Util.SIDES)
            buffer.putChar(s);
        for (char c: Util.CONDITIONS)
            buffer.putChar(c);

        long total = 0;
        for (String symbol: symbolsMap.keySet()) {
            byte[] sbytes = symbol.getBytes(Charset.forName(Util.ENC));
            if (buffer.remaining() < sbytes.length + 3) {
                buffer.flip();
                buffer.clear();
            }
            buffer.putShort(symbolsMap.get(symbol));
            buffer.put((byte) sbytes.length);
            buffer.put(sbytes);
            total += (sbytes.length + 3);   // short + 1-byte length of a symbol + symbol bytes count
        }
        buffer.putLong(total);

        buffer.flip();
    }

    /**
     * PRIVATE METHODS
     */

    private short parseSymbol(String symbol) {
        short symbolCode = nextFreeSymbolCode;
        if (symbolsMap.containsKey(symbol))
            symbolCode = symbolsMap.get(symbol);
        else
            symbolsMap.put(symbol, nextFreeSymbolCode++);
        return symbolCode;
    }

    private void putIfNotSame(long val, boolean same, ByteBuffer bb) {
        if (same)
            bb.put(Util.SPECIAL_BYTE);
        else {
            switch (type(val)) {
                case BYTE:
                    bb.put((byte)val);
                    break;
                case SHORT:
                    bb.putShort((short) val);
                    break;
                case INT:
                    bb.putInt((int)val);
                    break;
                default:
            }
        }
    }

    private TYPE type(long num) {
        if (num <= Byte.MAX_VALUE)
            return TYPE.BYTE;
        if (num <= Short.MAX_VALUE)
            return TYPE.SHORT;
        if (num <= Integer.MAX_VALUE)
            return TYPE.INT;
        return TYPE.LONG;
    }

    private byte packType(byte b, TYPE t, int shift) {
        switch (t) {
            case BYTE:
                return b;
            case SHORT:
                return (byte)(b | 1 << shift);
            case INT:
                return (byte)(b | 2 << shift);
            default:
                return (byte)(b | 3 << shift);
        }
    }

    public static void main(String[] args) {
        EbatEncoder enc = new EbatEncoder();
        byte  b = enc.packType(Util.SPECIAL_BYTE, TYPE.BYTE, 0);
        b = enc.packType(b, TYPE.SHORT, 2);
        b = enc.packType(b, TYPE.INT, 4);
        b = enc.packType(b, TYPE.LONG, 6);

        System.out.println(Integer.toBinaryString(b & 255));

        byte xch = 3;
        byte sd = 4;
        byte cond = 2;

        byte combined = (byte)(xch | sd << 2 | cond << 5);
        System.out.println(Integer.toBinaryString(combined & 255));
    }
}