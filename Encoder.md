package quantlab.compressor;

import quantlab.compressor.Util.TYPE;

import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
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
//        if (price == lastPrice) buffer.put(Util.SPECIAL_BYTE);
//        else {
            buffer.putInt(price);
            lastPrice = price;
//        }

        byte xchSideCond = Util.packXchSideCond(parts[1], parts[2], parts[3]);
        buffer.put(xchSideCond);

        // variable-length fields next
        short symbolCode = encodeSymbol(parts[0]);
        long sendTime = Long.parseLong(parts[4]);
        long recvTime = Long.parseLong(parts[5]);
        short size = Short.parseShort(parts[7]);

        // types byte for symbol, sendtime, recvtime and size
        TYPE symbolCodeType = Util.type(symbolCode);
        TYPE sendTimeType = Util.type(sendTime);
        TYPE recvTimeType = Util.type(recvTime);
        TYPE sizeType = Util.type(size);

        boolean symbolCodeSame = (symbolCode == lastSymbolCode);
        boolean sendSame = (sendTime == lastSendTime);
        boolean recvSame = (recvTime == sendTime);
        boolean sizeSame = (size == lastSize);

        if (symbolCodeSame) symbolCodeType = TYPE.BYTE; else lastSymbolCode = symbolCode;
        if (sendSame) sendTimeType = TYPE.BYTE; else lastSendTime = sendTime;
        if (recvSame) recvTimeType = TYPE.BYTE;
        if (sizeSame) sizeType = TYPE.BYTE; else lastSize = size;

        byte types = Util.packType((byte)0, symbolCodeType, 0);
        types = Util.packType(types, sendTimeType, 2);
        types = Util.packType(types, recvTimeType, 4);
        types = Util.packType(types, sizeType, 6);
        buffer.put(types);

        putIfNotSame(symbolCode, symbolCodeSame, buffer);
        putIfNotSame(sendTime, sendSame, buffer);
        putIfNotSame(recvTime, recvSame, buffer);
        putIfNotSame(size, sizeSame, buffer);

        buffer.flip();

        msgCount++;
    }

    @Override
    public void encodeMeta(FileChannel channel) throws IOException {
        int metaSize = 8 + 2 * 13 + symbolsMap.keySet().stream().mapToInt(s -> s.length() * 2 + 3).sum() + 4;
        ByteBuffer buffer = ByteBuffer.allocate(metaSize);

        buffer.putLong(msgCount);   // total message count

        // encode exchange, side and condition dictionaries
        for (char ex: Util.EXCHANGES)
            buffer.putChar(ex);
        for (char s: Util.SIDES)
            buffer.putChar(s);
        for (char c: Util.CONDITIONS)
            buffer.putChar(c);

        int total = 0;
        for (String symbol: symbolsMap.keySet()) {
            byte[] sbytes = symbol.getBytes(Charset.forName(Util.ENC));
            buffer.putShort(symbolsMap.get(symbol));
            buffer.put((byte) sbytes.length);
            buffer.put(sbytes);
            total += (sbytes.length + 3);   // short + 1-byte length of a symbol + symbol bytes count
        }
        buffer.putInt(total);

        buffer.flip();
        channel.write(buffer);
    }

    /**
     * PRIVATE METHODS
     */

    private short encodeSymbol(String symbol) {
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
            switch (Util.type(val)) {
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
                    bb.putLong(val);
            }
        }
    }

    private void putIfNotSame(short val, boolean same, ByteBuffer bb) {
        if (same)
            bb.put(Util.SPECIAL_BYTE);
        else {
            switch (Util.type(val)) {
                case BYTE:
                    bb.put((byte) val);
                    break;
                default:
                    bb.putShort(val);
            }
        }
    }
}