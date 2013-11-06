## Client-side CRDT space utilization

Test with:

```erlang
dummy_client:test_client_crdt(riak_dt_orset).
dummy_client:test_client_crdt(riak_dt_orswot).
```

Results: https://gist.github.com/csw/af92d114f1b41b174f48

## Server-side Optimized OR-Set write anomalies

To test with:
- 16 clients (fixed)
- 100 messages/client (= 1600 messages total)
- P(network error)=0.02
- P(request executed | network error)=0.1
- 1000 ms retry delay on error

```erlang
anomaly_tester:start_test(100, {0.02, 0.1, 1000}).
```

This will report the number of duplicate elements observed.

Clients have a delay of 10-15 ms between add/remove attempts.

Results:
- With retry delay of 1000 ms, observed 3-4 duplicates out of 1600.
 - This is approximately P(network error)&times;P(request executed | network error)&times;(# messages).
- With retry delay of 20 ms, duplicates was observed as 8/16000 = 5&times;10<sup>-4</sup>.
- With retry delay of 0 ms, duplicates = 0.