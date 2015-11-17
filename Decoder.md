package quantlab.compressor;

import quantlab.compressor.Util.TYPE;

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
    private static final int MAX_FIELD_LENGTH = 4 + 1 + 1 + 4 * 2 + 2 * 2;
    private static final int CHUNK_SIZE = 1024 * 4;

    private final ByteBuffer buffer = ByteBuffer.allocate(CHUNK_SIZE);

    private long msgCount;

    // map from symbols to their codes
    private final Map<Short, String> symbolsMap = new HashMap<>();

    private int lastPrice = -1;
    private short lastSymbolCode = -1;
    private long lastSendTime = -1;
    private long lastSize = -1;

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
            int price = buffer.getInt();
            if (price == Util.SPECIAL_BYTE) price = lastPrice; else lastPrice = price;

            char[] xchSideCond = Util.unpackXchSideCond(buffer.get());

            byte types = buffer.get();
            TYPE symbolType = Util.unpackType(types, 0);
            TYPE sendTimeType = Util.unpackType(types, 2);
            TYPE recvTimeType = Util.unpackType(types, 4);
            TYPE sizeType = Util.unpackType(types, 6);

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
            sb.append(",").append(size).append("\r\n");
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

