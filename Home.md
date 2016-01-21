Problem 1.1.35 in the text book solution:


`// Updated: 1/21/16 01:32am
// Kyle MacLagan
// CSCI 223 PA01

import java.util.Arrays;

public class PA01recent {

	public static void main(String[] args) {

		// Variables
		boolean RollAgain = true;
		int SIDES = 6;
		int rolls = 0;
		double[] tally = new double[2 * SIDES + 1];
		double[] percentage = new double[2 * SIDES + 1];
		double[] actual = new double[2 * SIDES + 1];

		// Create and fill Array for *actual* percentages
		for (int i = 1; i <= SIDES; i++)
			for (int j = 1; j <= SIDES; j++)
				actual[i + j] += 1.0;

		// Convert array into percentages and
		// then truncate to 3 decimals for comparisons
		for (int k = 2; k <= 2 * SIDES; k++) {
			actual[k] /= (double) (SIDES * SIDES);
			actual[k] = (int) (actual[k] * 1000);
			actual[k] = actual[k] / 1000;
			// System.out.println("Array number: " + k + " Prob: " + actual[k]);
		}

		// Generate Array of dice "rolled"
		while (RollAgain) {
			// Roll and store the die values and tally the index of the value
			rolls++;
			int val1 = (int) (Math.random() * SIDES) + 1;
			int val2 = (int) (Math.random() * SIDES) + 1;
			int rolltotal = val1 + val2;
			tally[rolltotal] += 1.0;

			// Convert current array into probability percentage
			// truncating to 3 decimals for comparisons.
			for (int k = 2; k <= 2 * SIDES; k++) {
				percentage[k] = tally[k] / rolls;
				percentage[k] = (int) (percentage[k] * 1000);
				percentage[k] = percentage[k] / 1000;
			}

			// Use boolean method to see if arrays are equal
			// if equal; ends program.
			if (Arrays.equals(percentage, actual))
				RollAgain = false;

		}
		System.out.println("Number of rolls: " + rolls);

		// Use loop below to print Percentage values and
		// Actual values to visually confirm match along the index

		// for (int i = 2; i < percentage.length; i++)
		// System.out.println("Index: " + i + " P-Value: " + percentage[i] + "
		// A-Value: " + actual[i]);
	}
}`
