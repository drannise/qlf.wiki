package qlf;

import java.util.Arrays;

/**
 * Created by drannise on 16/11/2015
 */
public class Util {
    public static final String ENC = "US-ASCII";

    public static final char[] EXCHANGES = new char[] {0, 0, 0, 0};
    public static final char[] SIDES = new char[] {'B', 'b', 'A', 'a', 'T'};
    public static final char[] CONDITIONS = new char[] {0, 0, 0, 0};

    public static final byte SPECIAL_BYTE = (byte)-1;

    public enum TYPE { BYTE, SHORT, INT, LONG }

    public static int packPrice(String d) {
        boolean neg = d.charAt(0) == '-';
        if (neg)
            d = d.substring(1);
        int precision = d.length() - d.indexOf(".") - 1;
        if (precision == d.length())
            precision = 0;
        int num = (int)(Double.parseDouble(d) * (int)Math.pow(10, precision));
        // save the precision bits at 28-31 hoping we don't have this big price number
        num |= precision << 27;
        if (neg)
            num |= 1 << 31;
        return num;
    }

    public static String unpackPrice(int price) {
        int precision = (price >> 27) & 15;
        price &= ~(15 << 27);

        boolean neg = (price >>> 31) == 1;
        //noinspection NumericOverflow
        price &= Integer.MAX_VALUE;

        String d = String.valueOf(price);
        if (precision == 0)
            return (neg) ? "-" + d : d;
        if (precision == d.length())
            return (neg) ? "-0." + d : "0." + d;
        if (neg)
            d = "-" + d;
        int fp = d.length() - precision;
        return d.substring(0, fp) + "." + d.substring(fp);
    }

    public static byte packXchSideCond(String exchange, String side, String condition) {
        byte xch = getByteForChar(exchange.charAt(0), EXCHANGES);
        byte sd = getByteForChar(side.charAt(0), SIDES);
        byte cond = getByteForChar(condition.charAt(0), CONDITIONS);

        return  (byte) (xch | sd << 2 | cond << 5);
    }

    public static char[] unpackXchSideCond(byte xchSideCond) {
        byte xch = (byte)(xchSideCond & (byte)3);       // 00000011
        byte side = (byte)(xchSideCond >>> 2 & (byte)7);     // 00011100
        byte cond = (byte)(xchSideCond >>> 5 & (byte)3);     // 01100000
        return new char[] { EXCHANGES[xch], SIDES[side], CONDITIONS[cond]};
    }

    private static byte getByteForChar(char ch, char[] chars) {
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
}
