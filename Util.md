package qlf;

import java.util.Arrays;

/**
 * Created by drannise on 15/11/15
 */
public class Util {
    public static final String ENC = "US-ASCII";

    public static final char[] EXCHANGES = new char[] {0, 0, 0, 0};
    public static final char[] SIDES = new char[] {'B', 'b', 'A', 'a', 'T'};
    public static final char[] CONDITIONS = new char[] {0, 0, 0, 0};

    public static final int BYTE_POS_PRICE = 7;
    public static final int BYTE_POS_XSC = 6;
    public static final int BYTE_POS_SYMBOL = 3;
    public static final int BYTE_POS_SENDTIME = 2;
    public static final int BYTE_POS_RECVTIME = 1;
    public static final int BYTE_POS_SIZE = 0;

    public enum TYPE { BYTE, SHORT, INT, LONG }

    public static int packPrice(String d) {
        boolean neg = d.charAt(0) == '-';
        if (neg)
            d = d.substring(1);
        int num = Integer.parseInt(d.replace(".", ""));
        if (neg)
            num = -num;
        return num;
    }

    public static byte packPricePrecision(String d) {
        byte precision = (byte)(d.length() - d.indexOf(".") - 1);
        if (precision == d.length())
            precision = 0;
        return precision;
    }

    public static String unpackPrice(int price, byte precision) {
        boolean neg = price < 0;
        if (neg)
            price = -price;

        String d = String.valueOf(price);
        if (precision == 0)
            return (neg) ? "-" + d : d;
        if (precision == d.length())
            return (neg) ? "-0." + d : "0." + d;
        if (precision > d.length()) {
            int dlen = d.length();
            for (int i = 0; i < precision - dlen; i++)
                d = "0" + d;
            return (neg) ? "-0." + d: "0." + d;
        }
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
        int xch = (xchSideCond & (byte)3);               // 00000011
        int side = (xchSideCond >>> 2 & (byte)7);        // 00011100
        int cond = (xchSideCond >>> 5 & (byte)3);        // 01100000
        return new char[] { EXCHANGES[xch], SIDES[side], CONDITIONS[cond]};
    }

    public static TYPE type(long num) {
        if (num <= Byte.MAX_VALUE && num >= Byte.MIN_VALUE)
            return TYPE.BYTE;
        if (num <= Short.MAX_VALUE && num >= Short.MIN_VALUE)
            return TYPE.SHORT;
        if (num <= Integer.MAX_VALUE && num >= Integer.MIN_VALUE)
            return TYPE.INT;
        return TYPE.LONG;
    }

    public static byte packType(byte b, TYPE t, int shift) {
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

    public static TYPE unpackType(byte b, int offset) {
        byte offs = (byte)(3<<offset);
        byte typeByte =(byte)((b & offs) >>> offset);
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

    public static byte setBit(byte b, int pos) {
        return (byte)(b | (1 << pos));
    }

    public static boolean bitSet(byte b, int pos) {
        return  ((b >> pos) & 1) == 1;
    }

    /**
     * PRIVATE FUNCTIONS
     */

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
