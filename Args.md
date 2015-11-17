package quantlab.compressor;

import java.nio.file.Files;
import java.nio.file.Paths;

/**
 * Created by drannise on 14/11/15
 */
public class Args {
    public enum Action { Compression, Decompression  }

    private final Action action;
    private final String inputFile;
    private final String outputFile;

    public Args(Action action, String inputFile, String outputFile) {
        this.action = action;
        this.inputFile = inputFile;
        this.outputFile = outputFile;
    }

    public Action action() {
        return action;
    }

    public String inputFile() {
        return inputFile;
    }

    public String outputFile() {
        return outputFile;
    }

    public static Args parse(String[] args) {
        if (args.length < 2)
            throw new IllegalArgumentException(usage());
        Action action = (args[0].equals("-d")) ? Action.Decompression : Action.Compression;
        String inp = args[args.length - 2];
        String out = args[args.length - 1];
        if (!Files.exists(Paths.get(inp)))
            throw new IllegalArgumentException("Input file does not exist: " + inp + ". " + usage());
        return new Args(action, inp, out);
    }

    /**
     * PRIVATE HELPER FUNCTIONS
     */

    private static String usage() {
        return "Usage: quantlib_compressor.sh [option] inputFile outputFile\n" +
                "inputFile – path to the input file\n" +
                "outputFile = path to the output file\n" +
                "Where [option] is –c or –d  (-c = compress, -d = decompress)";
    }
}
