qz
package quantlab.compressor;

import java.nio.ByteBuffer;
import java.nio.charset.Charset;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

/**
 * Created by drannise on 15/11/15
 */
public class EbatEncoder implements Encoder {
    private static final char[] EXCHANGES = new char[] {0, 0, 0, 0};
    private static final char[] SIDES = new char[] {'B', 'b', 'A', 'a', 'T'};
    private static final char[] CONDITIONS = new char[] {0, 0, 0, 0};
    private static final byte NULL_BYTE = (byte)0;

    private enum TYPES { BYTE, SHORT, INT, LONG }

    // map from symbols to their codes
    private final Map<String, Short> symbolsMap = new HashMap<>();
    private short freeCode = 1;

    private short lastCode = -1;
    private long lastTime = -1;
    private long lastPrice = -1;
    private long lastSize = -1;

    @Override
    public void encodeLine(String line, ByteBuffer bb) {
        String[] parts = line.split(",");
        if (parts.length != 8) {
            System.out.println("invalid line in input: " + line);
            return;
        }

        bb.clear();

        packSymbol(parts[0], bb);
        packXchSideCond(parts[1], parts[2], parts[3], bb);

        long sendTime = Long.parseLong(parts[4]);
        long recvTime = Long.parseLong(parts[5]);
        long price = doubleToLong(parts[6]);
        long size = Long.parseLong(parts[7]);

        // types byte for the last 4 numbers
        TYPES sendTimeType = type(sendTime);
        TYPES recvTimeType = type(recvTime);
        TYPES priceType = type(price);
        TYPES sizeType = type(size);

        boolean sendSame = (sendTime == lastTime);
        boolean recvSame = (recvTime == sendTime);
        boolean priceSame = (price == lastPrice);
        boolean sizeSame = (size == lastSize);

        if (sendSame) sendTimeType = TYPES.BYTE; else lastTime = sendTime;
        if (recvSame) recvTimeType = TYPES.BYTE;
        if (priceSame) priceType = TYPES.BYTE; else lastPrice = price;
        if (sizeSame) sizeType = TYPES.BYTE; else lastSize = size;

        byte types = packType(NULL_BYTE, sendTimeType, 0);
        types = packType(types, recvTimeType, 2);
        types = packType(types, priceType, 4);
        types = packType(types, sizeType, 6);
        bb.put(types);

        putIfNotSame(sendTime, sendSame, bb);
        putIfNotSame(recvTime, recvSame, bb);
        putIfNotSame(price, priceSame, bb);
        putIfNotSame(size, sizeSame, bb);

        bb.flip();
    }

    private void packSymbol(String symbol, ByteBuffer bb) {
        short symbolCode = freeCode;
        if (symbolsMap.containsKey(symbol))
            symbolCode = symbolsMap.get(symbol);
        else
            symbolsMap.put(symbol, freeCode++);
        boolean codeSame = (symbolCode == lastCode);
        if (!codeSame)
            lastCode = symbolCode;

        putIfNotSame(symbolCode, codeSame, bb);
    }

    private void packXchSideCond(String exchange, String side, String condition, ByteBuffer bb) {
        byte xch = getByteForChar(exchange.charAt(0), EXCHANGES);
        byte sd = getByteForChar(side.charAt(0), SIDES);
        byte cond = getByteForChar(condition.charAt(0), CONDITIONS);

        byte combined = (byte) (xch | sd << 2 | cond << 5);
        bb.put(combined);
    }

    private void putIfNotSame(long val, boolean same, ByteBuffer bb) {
        if (same)
            bb.put(NULL_BYTE);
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

    private TYPES type(Long num) {
        if (num <= Byte.MAX_VALUE)
            return TYPES.BYTE;
        if (num <= Short.MAX_VALUE)
            return TYPES.SHORT;
        if (num <= Integer.MAX_VALUE)
            return TYPES.INT;
        return TYPES.LONG;
    }

    private byte packType(byte b, TYPES t, int shift) {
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

    private long doubleToLong(String d) {
        int precision = d.length() - d.indexOf(".") - 1;
        if (precision == d.length())
            precision = 0;
        long num = (long)Double.parseDouble(d) * 10^precision;
        // save the precision bit in bits 28-31 hoping these bits are 0
        num |= (15 | precision) << 27;
        return num;
    }

    private byte getByteForChar(char ch, char[] chars) {
        for (byte b = (byte)0; b < chars.length; b++) {
            if (chars[b] == ch)
                return b;
            if (chars[b] == 0) {
                chars[b] = ch;
                return b;
            }
        }
        throw new IndexOutOfBoundsException("Too many exchanges/sides/conditions. " +
                "You have " + Arrays.toString(chars) + ". You try to add " + ch);
    }

    @Override
    public void encodeMeta(ByteBuffer bb) {
        bb.clear();

        long total = 0;
        for (String symbol: symbolsMap.keySet()) {
            byte[] sbytes = symbol.getBytes(Charset.forName("US-ASCII"));
            if (bb.remaining() < sbytes.length + 3) {
                bb.flip();
                bb.clear();
            }
            bb.putShort(symbolsMap.get(symbol));
            bb.put((byte)sbytes.length);
            bb.put(sbytes);
            total += (sbytes.length + 3);   // short + 1-byte length of a symbol + symbol bytes count
        }
        bb.putLong(total);

        bb.flip();
    }

    public static void main(String[] args) {
        EbatEncoder enc = new EbatEncoder();
        byte  b = enc.packType(NULL_BYTE, TYPES.BYTE, 0);
        b = enc.packType(b, TYPES.SHORT, 2);
        b = enc.packType(b, TYPES.INT, 4);
        b = enc.packType(b, TYPES.LONG, 6);

        System.out.println(Integer.toBinaryString(b & 255));

        byte xch = 3;
        byte sd = 4;
        byte cond = 2;

        byte combined = (byte)(xch | sd << 2 | cond << 5);
        System.out.println(Integer.toBinaryString(combined & 255));
    }
}
Comment on gist
 
Leave a comment
 Comment
 Desktop version