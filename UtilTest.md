package qlf;

import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.*;

/**
 * Created by drannise on 15/11/2015
 */
public class UtilTest {
    @Before
    public void setUp() {
        Util.EXCHANGES[0] = 'N';
        Util.EXCHANGES[1] = 'R';
        Util.EXCHANGES[2] = 'X';
        Util.EXCHANGES[3] = 'S';
        Util.CONDITIONS[0] = 'A';
        Util.CONDITIONS[1] = 'B';
        Util.CONDITIONS[2] = 'C';
        Util.CONDITIONS[3] = 'D';
    }

    @Test
    public void testPricePacking() {
        assertEquals(Util.packPrice("12345"), 12345);
        assertEquals(Util.packPrice("0"), 0);
        assertEquals(Util.packPrice("0.07"), 7);
        assertEquals(Util.packPrice("0.12345"), 12345);
        assertEquals(Util.packPrice("1.2345"), 12345);
        assertEquals(Util.packPrice("12.345"), 12345);
        assertEquals(Util.packPrice("-12345"), -12345);
        assertEquals(Util.packPrice("-0.07"), -7);
        assertEquals(Util.packPrice("-0.12345"), -12345);
        assertEquals(Util.packPrice("-1.2345"), -12345);
        assertEquals(Util.packPrice("-12.345"), -12345);

        assertEquals(Util.packPrice("146.14"), 14614);
        assertEquals(Util.packPrice("0.0025"), 25);
        assertEquals(Util.packPrice("107.1328125"), 1071328125);
        assertEquals(Util.packPrice("-0.01"), -1);
        assertEquals(Util.packPrice("-1"), -1);
    }

    @Test
    public void testPricePrecisionPacking() {
        assertEquals(Util.packPricePrecision("12345"), 0);
        assertEquals(Util.packPricePrecision("0"), 0);
        assertEquals(Util.packPricePrecision("0.07"), 2);
        assertEquals(Util.packPricePrecision("0.12345"), 5);
        assertEquals(Util.packPricePrecision("1.2345"), 4);
        assertEquals(Util.packPricePrecision("12.345"), 3);
        assertEquals(Util.packPricePrecision("-12345"), 0);
        assertEquals(Util.packPricePrecision("-0.07"), 2);
        assertEquals(Util.packPricePrecision("-0.12345"), 5);
        assertEquals(Util.packPricePrecision("-1.2345"), 4);
        assertEquals(Util.packPricePrecision("-12.345"), 3);

        assertEquals(Util.packPricePrecision("146.14"), 2);
        assertEquals(Util.packPricePrecision("0.0025"), 4);
        assertEquals(Util.packPricePrecision("107.1328125"), 7);
        assertEquals(Util.packPricePrecision("-0.01"), 2);
        assertEquals(Util.packPricePrecision("-1"), 0);
    }

    @Test
    public void testPriceUnpacking() {
        assertEquals(Util.unpackPrice(12345, (byte)0), "12345");
        assertEquals(Util.unpackPrice(0, (byte)0), "0");
        assertEquals(Util.unpackPrice(7, (byte)2), "0.07");
        assertEquals(Util.unpackPrice(12345, (byte)5), "0.12345");
        assertEquals(Util.unpackPrice(12345, (byte)4), "1.2345");
        assertEquals(Util.unpackPrice(12345, (byte)3), "12.345");
        assertEquals(Util.unpackPrice(-12345, (byte)0), "-12345");
        assertEquals(Util.unpackPrice(-12345, (byte)5), "-0.12345");
        assertEquals(Util.unpackPrice(-12345, (byte)4), "-1.2345");
        assertEquals(Util.unpackPrice(-12345, (byte)3), "-12.345");

        assertEquals(Util.unpackPrice(14614, (byte)2), "146.14");
        assertEquals(Util.unpackPrice(25, (byte)4), "0.0025");
        assertEquals(Util.unpackPrice(1071328125, (byte)7), "107.1328125");
        assertEquals(Util.unpackPrice(-1, (byte)2), "-0.01");
        assertEquals(Util.unpackPrice(-1, (byte)0), "-1");
    }

//    @Test
//    public void testPricePackingUnpacking() {
//        assertEquals(Util.unpackPrice(Util.packPrice("146.14")), "146.14");
//    }

    @Test
    public void testXchSideCondPacking() {
        assertEquals(Util.packXchSideCond("N", "T", "C"), 80);      // 1010000
        assertEquals(Util.packXchSideCond("X", "B", "D"), 98);      // 1100010
        assertEquals(Util.packXchSideCond("S", "a", "B"), 47);      // 0101111
        assertEquals(Util.packXchSideCond("R", "A", "A"), 9);       // 0001001
        assertEquals(Util.packXchSideCond("X", "b", "B"), 38);      // 0100110
    }

    @Test
    public void testXchSideCondUnpacking() {
        assertArrayEquals(Util.unpackXchSideCond((byte) 80), new char[]{'N', 'T', 'C'});
        assertArrayEquals(Util.unpackXchSideCond((byte) 98), new char[]{'X', 'B', 'D'});
        assertArrayEquals(Util.unpackXchSideCond((byte) 47), new char[]{'S', 'a', 'B'});
        assertArrayEquals(Util.unpackXchSideCond((byte) 9), new char[]{'R', 'A', 'A'});
        assertArrayEquals(Util.unpackXchSideCond((byte) 38), new char[]{'X', 'b', 'B'});
    }

    @Test
    public void testType() {
        assertEquals(Util.type(Byte.MAX_VALUE), Util.TYPE.BYTE);
        assertEquals(Util.type(Short.MAX_VALUE), Util.TYPE.SHORT);
        assertEquals(Util.type(Integer.MAX_VALUE), Util.TYPE.INT);
        assertEquals(Util.type(Long.MAX_VALUE), Util.TYPE.LONG);
    }

    @Test
    public void testPackType() {
        assertEquals(Util.packType((byte) 0, Util.TYPE.BYTE, 0), 0);
        assertEquals(Util.packType((byte) 0, Util.TYPE.SHORT, 2), 4);
        assertEquals(Util.packType((byte) 0, Util.TYPE.INT, 4), 32);
        assertEquals(Util.packType((byte) 0, Util.TYPE.LONG, 6), -64);
    }

    @Test
    public void testUnpackType() {
        assertEquals(Util.unpackType((byte) 0, 0), Util.TYPE.BYTE);
        assertEquals(Util.unpackType((byte) 4, 2), Util.TYPE.SHORT);
        assertEquals(Util.unpackType((byte) 32, 4), Util.TYPE.INT);
        assertEquals(Util.unpackType((byte) -64, 6), Util.TYPE.LONG);
    }

    @Test
    public void testSetBit() {
        assertEquals(Util.setBit((byte)0, 0), 1);
        assertEquals(Util.setBit((byte)0, 1), 2);
        assertEquals(Util.setBit((byte)0, 2), 4);
        assertEquals(Util.setBit((byte)0, 3), 8);
        assertEquals(Util.setBit((byte)0, 4), 16);
        assertEquals(Util.setBit((byte)0, 5), 32);
        assertEquals(Util.setBit((byte) 0, 6), 64);
        assertEquals(Util.setBit((byte) 0, 7), -128);

        assertEquals(Util.setBit((byte) 5, 0), 5);
        assertEquals(Util.setBit((byte) 5, 1), 7);
    }

    @Test
    public void testBitSet() {
        assertTrue(Util.bitSet((byte) 1, 0));
        assertTrue(Util.bitSet((byte) 2, 1));
        assertTrue(Util.bitSet((byte) 4, 2));
        assertTrue(Util.bitSet((byte) 8, 3));
        assertTrue(Util.bitSet((byte) 16, 4));
        assertTrue(Util.bitSet((byte) 32, 5));
        assertTrue(Util.bitSet((byte) 64, 6));
        assertTrue(Util.bitSet((byte) -128, 7));

        assertTrue(Util.bitSet((byte) 5, 0));
        assertFalse(Util.bitSet((byte) 5, 1));
    }
}

