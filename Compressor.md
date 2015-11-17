package quantlab.compressor;

import java.io.IOException;
import java.io.PrintWriter;
import java.io.RandomAccessFile;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Iterator;
import java.util.stream.Stream;

/**
 * Created by drannise on 14/11/15
 */
public class Compressor {
    public static final int PAGE_SIZE = 1024 * 4;

    public static void main(String[] args) {
        Args parsed = Args.parse(args);

        if (parsed.action() == Args.Action.Compression)
            compress(parsed.inputFile(), parsed.outputFile());
        else
            decompress(parsed.inputFile(), parsed.outputFile());

        printStats(parsed.inputFile(), parsed.outputFile());
    }

    private static void compress(String inputFile, String outputFile) {
        try (Stream<String> lines = Files.lines(Paths.get(inputFile), StandardCharsets.US_ASCII);
             FileChannel writeChannel = new RandomAccessFile(outputFile, "rw").getChannel()) {

            writeChannel.truncate(0);
            ByteBuffer bb = ByteBuffer.allocate(PAGE_SIZE);
            Encoder encoder = new EbatEncoder();

            Iterator<String> it = lines.iterator();
            while(it.hasNext()) {
                encoder.encodeLine(it.next(), bb);
                writeChannel.write(bb);
            }
            encoder.encodeMeta(writeChannel);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void decompress(String inputFile, String outputFile) {
        try (PrintWriter writer = new PrintWriter(outputFile, "US-ASCII");
             FileChannel readChannel = new RandomAccessFile(inputFile, "rw").getChannel()) {

            Decoder decoder = new EbatDecoder();
            decoder.decodeMeta(readChannel);

            readChannel.position(0);
            decoder.decodeLines(readChannel, writer);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void printStats(String inputFile, String outputFile) {
        try {
            long insz = Files.size(Paths.get(inputFile));
            long outsz = Files.size(Paths.get(outputFile));
            System.out.println("Uncompressed: " + insz);
            System.out.println("Compressed: " + outsz);
            System.out.println("Ratio: " + (double)outsz / insz * 100);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
