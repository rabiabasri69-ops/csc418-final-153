package pk.edu.comsats.csc418;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    private final Calculator calc = new Calculator();

    @Test
    void testAdd() {
        assertEquals(10, calc.add(5, 5));
    }

    @Test
    void testSubtract() {
        assertEquals(5, calc.subtract(10, 5));
    }

    @Test
    void testMultiply() {
        assertEquals(25, calc.multiply(5, 5));
    }

    @Test
    void testDivide() {
        assertEquals(2, calc.divide(10, 5));
    }

    @Test
    void testDivideByZero() {
        assertThrows(ArithmeticException.class,
                () -> calc.divide(10, 0));
    }

    // Personal score formula: score(x) = 2x + 10

    @Test
    void testScoreForFive() {
        assertEquals(20, App.calculateScore(5));
    }

    @Test
    void testScoreForTen() {
        assertEquals(30, App.calculateScore(10));
    }

    @Test
    void testScoreForZero() {
        assertEquals(10, App.calculateScore(0));
    }
}
