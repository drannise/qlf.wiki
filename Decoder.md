package qlf;

import qlf.Util.TYPE;

import java.nio.ByteBuffer;
import java.nio.charset.Charset;
import java.util.HashMap;
import java.util.Map;

/**
 * Created by drannise on 16/11/2015
 */
public class EbatDecoder implements Decoder {
    private static final int MAX_FIELD_LENGTH = 2 + 1 + 4 * 3 + 2;

    private static final char[] EXCHANGES = new char[] {0, 0, 0, 0};
    private static final char[] SIDES = new char[] {'B', 'b', 'A', 'a', 'T'};
    private static final char[] CONDITIONS = new char[] {0, 0, 0, 0};

    private long msgCount;

    // map from symbols to their codes
    private final Map<Short, String> symbolsMap = new HashMap<>();

    private int lastPrice = -1;
    private short lastSymbolCode = -1;
    private long lastSendTime = -1;
    private long lastSize = -1;

    @Override
    public void decodeMeta(ByteBuffer buffer) {
        msgCount = buffer.getLong();    // total message count

        // decode exchange, side and condition dictionaries
        for (int i = 0; i < EXCHANGES.length; i++)
            EXCHANGES[i] = buffer.getChar();
        for (int i = 0; i < SIDES.length; i++)
            SIDES[i] = buffer.getChar();
        for (int i = 0; i < CONDITIONS.length; i++)
            CONDITIONS[i] = buffer.getChar();

        while (buffer.hasRemaining() && buffer.remaining() > 8) {
            short code = buffer.getShort();
            byte len = buffer.get();
            byte[] symBytes = new byte[len];
            buffer.get(symBytes);
            String sym = new String(symBytes, Charset.forName(Util.ENC));
            symbolsMap.put(code, sym);
        }
    }

    @Override
    public String decodeLines(ByteBuffer buffer) {
        StringBuilder sb = new StringBuilder();

        while (msgCount > 0 &&  buffer.hasRemaining() && buffer.remaining() > MAX_FIELD_LENGTH) {

            int price = buffer.getInt();
            if (price == Util.SPECIAL_BYTE) price = lastPrice; else lastPrice = price;

            char[] xchSideCond = Util.unpackXchSideCond(buffer.get());

            byte types = buffer.get();
            TYPE symbolType = unpackType(types, 0);
            TYPE sendTimeType = unpackType(types, 1);
            TYPE recvTimeType = unpackType(types, 2);
            TYPE sizeType = unpackType(types, 3);

            short symbolCode = (short)getLong(buffer, symbolType);
            if (symbolCode == Util.SPECIAL_BYTE) symbolCode = lastSymbolCode; else lastSymbolCode = symbolCode;
            long sendTime = getLong(buffer, sendTimeType);
            if (sendTime == Util.SPECIAL_BYTE) sendTime = lastSendTime; else lastSendTime = sendTime;
            long recvTime = getLong(buffer, recvTimeType);
            if (recvTime == Util.SPECIAL_BYTE) recvTime = sendTime;
            long size = getLong(buffer, sizeType);
            if (size == Util.SPECIAL_BYTE) size = lastSize; else lastSize = size;

            sb.append(symbolsMap.get(symbolCode));
            sb.append(",").append(xchSideCond[0]);
            sb.append(",").append(xchSideCond[1]);
            sb.append(",").append(xchSideCond[2]);
            sb.append(",").append(sendTime);
            sb.append(",").append(recvTime);
            sb.append(",").append(Util.unpackPrice(price));
            sb.append(",").append(size).append(System.lineSeparator());
            msgCount--;
        }

        return sb.toString();
    }

    /**
     * PRIVATE METHODS
     */

    private TYPE unpackType(byte b, int offset) {
        byte[] masks = new byte[] {(byte)3, (byte)3<<2, (byte)3<<4, (byte)(3<<6) };
        byte typeByte =(byte)(b & masks[offset]);
        switch (typeByte) {
            case 0:
                return TYPE.BYTE;
            case 1:
                return TYPE.SHORT;
            case 2:
                return TYPE.INT;
            default:
                return TYPE.LONG;
        }
    }

    private long getLong(ByteBuffer bb, TYPE t) {
        switch (t) {
            case BYTE:
                return bb.get();
            case SHORT:
                return bb.getShort();
            case INT:
                return bb.getInt();
            default:
                return bb.getLong();
        }
    }
}
