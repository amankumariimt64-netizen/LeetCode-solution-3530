
import java.util.*;

class Solution {
//you must notice what is actually asking in this question int or long
    public int maxProfit(int n, int[][] edges, int[] score) {

        int total = 1 << n;

        // prereq[i] stores all parents of node i
        int[] prereq = new int[n];

        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];

            prereq[v] |= (1 << u);
        }

        // dp[mask] = maximum profit for processed nodes in mask
        long[] dp = new long[total];

        Arrays.fill(dp, Long.MIN_VALUE);

        dp[0] = 0;

        // Iterate through all possible masks
        for (int mask = 0; mask < total; mask++) {

            if (dp[mask] == Long.MIN_VALUE) {
                continue;
            }

            // Next position (1-based)
            int position = Integer.bitCount(mask) + 1;

            // Try selecting every unprocessed node
            for (int i = 0; i < n; i++) {

                // Check whether node i is already processed
                if ((mask & (1 << i)) != 0) {
                    continue;
                }

                // Check whether all prerequisites are processed
                if ((mask & prereq[i]) == prereq[i]) {

                    int newMask = mask | (1 << i);

                    long profit = dp[mask]
                                + (long) score[i] * position;

                    dp[newMask] = Math.max(
                        dp[newMask],
                        profit
                    );
                }
            }
        }

        return (int)dp[total - 1];
    }
}
