package qlf;

import qlf.Util.TYPE;

import java.io.IOException;
import java.io.PrintWriter;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.charset.Charset;
import java.util.HashMap;
import java.util.Map;

/**
 * Created by drannise on 16/11/2015
 */
public class EbatDecoder implements Decoder {
    private static final int MAX_FIELD_LENGTH = 1 + 4 + 1 + 1 + 1 + 4 * 2 + 2 * 2;
    private static final int CHUNK_SIZE = 1024 * 4;

    private final ByteBuffer buffer = ByteBuffer.allocate(CHUNK_SIZE);

    private long msgCount;

    // map from codes to symbols
    private final Map<Short, String> symbolsMap = new HashMap<>();

    private int currPrice;
    private byte currPrecision;
    private byte currXchSideCond;
    private short currSymbolCode;
    private long currSendTime;
    private long currSize;

    @Override
    public void decodeMeta(FileChannel channel) throws IOException {
        long channelSize = channel.size();
        channel.position(channelSize - 4);
        flush(channel, buffer);
        int dictSz = buffer.getInt();

        int totalMetaSize = 8 + 2 * 13 + dictSz + 4;
        channel.position(channelSize - totalMetaSize);
        ByteBuffer bbMeta = ByteBuffer.allocate(totalMetaSize);
        channel.read(bbMeta);
        bbMeta.flip();

        msgCount = bbMeta.getLong();    // total message count

        // decode exchange, side and condition dictionaries
        for (int i = 0; i < Util.EXCHANGES.length; i++)
            Util.EXCHANGES[i] = bbMeta.getChar();
        for (int i = 0; i < Util.SIDES.length; i++)
            Util.SIDES[i] = bbMeta.getChar();
        for (int i = 0; i < Util.CONDITIONS.length; i++)
            Util.CONDITIONS[i] = bbMeta.getChar();

        while (bbMeta.hasRemaining() && bbMeta.remaining() > 8) {
            short code = bbMeta.getShort();
            byte len = bbMeta.get();
            byte[] symBytes = new byte[len];
            bbMeta.get(symBytes);
            String sym = new String(symBytes, Charset.forName(Util.ENC));
            symbolsMap.put(code, sym);
        }
    }

    @Override
    public void decodeLines(FileChannel channel, PrintWriter writer) throws IOException {
        StringBuilder sb = new StringBuilder();
        flush(channel, buffer);

        while (msgCount > 0) {
            byte values = buffer.get();

            if (Util.bitSet(values, Util.BYTE_POS_PRICE)) {
                currPrecision = buffer.get();
                TYPE priceType = Util.unpackType(currPrecision, 4);
                currPrice = (int)getLong(buffer, priceType);
                currPrecision = (byte)(currPrecision & 15);         // mask-off the higher 4 bits, they are not needed any more
            }

            if (Util.bitSet(values, Util.BYTE_POS_XSC)) currXchSideCond = buffer.get();
            char[] xchSideCond = Util.unpackXchSideCond(currXchSideCond);

            byte types = buffer.get();
            TYPE symbolType = Util.unpackType(types, 0);
            TYPE sendTimeType = Util.unpackType(types, 2);
            TYPE recvTimeType = Util.unpackType(types, 4);
            TYPE sizeType = Util.unpackType(types, 6);

            if (Util.bitSet(values, Util.BYTE_POS_SYMBOL)) currSymbolCode = (short)getLong(buffer, symbolType);
            if (Util.bitSet(values, Util.BYTE_POS_SENDTIME)) currSendTime = getLong(buffer, sendTimeType);
            long lastRecvTime = currSendTime;
            if (Util.bitSet(values, Util.BYTE_POS_RECVTIME)) lastRecvTime = getLong(buffer, recvTimeType);
            if (Util.bitSet(values, Util.BYTE_POS_SIZE)) currSize = getLong(buffer, sizeType);

            sb.append(symbolsMap.get(currSymbolCode));
            sb.append(",").append(xchSideCond[0]);
            sb.append(",").append(xchSideCond[1]);
            sb.append(",").append(xchSideCond[2]);
            sb.append(",").append(currSendTime);
            sb.append(",").append(lastRecvTime);
            sb.append(",").append(Util.unpackPrice(currPrice, currPrecision));
            sb.append(",").append(currSize).append("\r\n");
            msgCount--;

            writer.append(sb.toString());
            sb.setLength(0);

            if (buffer.remaining() < MAX_FIELD_LENGTH) {
                channel.position(channel.position() - buffer.remaining());
                flush(channel, buffer);
            }
        }
    }

    /**
     * PRIVATE METHODS
     */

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

    private void flush(FileChannel channel, ByteBuffer buffer) throws IOException {
        buffer.clear();
        channel.read(buffer);
        buffer.flip();
    }
}

