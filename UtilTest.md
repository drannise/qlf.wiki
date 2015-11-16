package qlf;

import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertArrayEquals;

/**
 * Created by drannise on 16/11/2015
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
        assertEquals(Util.packPrice("12345"), 12345);           // 00000000000000000011000000111001
        assertEquals(Util.packPrice("0"), 0);                   // 00000000000000000000000000000000
        assertEquals(Util.packPrice("0.12345"), 671100985);     // 00101000000000000011000000111001
        assertEquals(Util.packPrice("1.2345"), 536883257);      // 00100000000000000011000000111001
        assertEquals(Util.packPrice("12.345"), 402665529);      // 00011000000000000011000000111001
        assertEquals(Util.packPrice("-12345"), -2147471303);    // 10000000000000000011000000111001
        assertEquals(Util.packPrice("-0.12345"), -1476382663);  // 10101000000000000011000000111001
        assertEquals(Util.packPrice("-1.2345"), -1610600391);   // 10100000000000000011000000111001
        assertEquals(Util.packPrice("-12.345"), -1744818119);   // 10011000000000000011000000111001
    }

    @Test
    public void testPriceUnpacking() {
        assertEquals(Util.unpackPrice(12345), "12345");           // 00000000000000000011000000111001
        assertEquals(Util.unpackPrice(0), "0");                   // 00000000000000000000000000000000
        assertEquals(Util.unpackPrice(671100985), "0.12345");     // 00101000000000000011000000111001
        assertEquals(Util.unpackPrice(536883257), "1.2345");      // 00100000000000000011000000111001
        assertEquals(Util.unpackPrice(402665529), "12.345");      // 00011000000000000011000000111001
        assertEquals(Util.unpackPrice(-2147471303), "-12345");    // 10000000000000000011000000111001
        assertEquals(Util.unpackPrice(-1476382663), "-0.12345");  // 10101000000000000011000000111001
        assertEquals(Util.unpackPrice(-1610600391), "-1.2345");   // 10100000000000000011000000111001
        assertEquals(Util.unpackPrice(-1744818119), "-12.345");   // 10011000000000000011000000111001
    }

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
        assertArrayEquals(Util.unpackXchSideCond((byte)80), new char[] {'N', 'T', 'C'});
        assertArrayEquals(Util.unpackXchSideCond((byte)98), new char[]{'X', 'B', 'D'});
        assertArrayEquals(Util.unpackXchSideCond((byte)47), new char[] {'S', 'a', 'B'});
        assertArrayEquals(Util.unpackXchSideCond((byte)9), new char[] {'R', 'A', 'A'});
        assertArrayEquals(Util.unpackXchSideCond((byte)38), new char[] {'X', 'b', 'B'});
    }
}
