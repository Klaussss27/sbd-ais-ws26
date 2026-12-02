# Exercise 8 — Alert early, correct later

## My choice

I chose option B: Spark sends an alert as soon as it sees three severe crashes for a user in a ten-second window. It sends an update whenever the count changes. This lets the on-call engineer act quickly while operations waits for the later counts.

The query uses update mode and a 30-second watermark to allow for late records. Readers need to keep the latest count for each user and interval and handle repeated messages. Records that arrive after Spark has dropped the window can still be missed.

## How it works

Spark processes records in micro-batches and keeps counts for open windows. It can send an alert before a window closes, so the pager does not have to wait for the watermark. Once the watermark passes a window, Spark can remove its state.

The checkpoint stores the input offsets and aggregation state. After the simulated crash, Spark resumed the same query with a new run ID. Like the state-file approach in Exercise 7, it keeps progress separately from the output. A crash after writing to Kafka can cause a batch to be written again.

The pager only uses the first message for each problem. In this run it ignored 156 updates and 4 repeats; without that check, the on-call engineer could be paged several times for the same problem. Operations keeps the latest count instead.

## Results

The original example was fast (p95 **7.9 s**), but only **87.9%** of the operations report was correct because it missed late records.

With option B, the check processed 260,000 records, including 13,014 late records, and restarted the query once:

- **On-call:** all 660 problems were paged; delay was p50 **-0.2 s** and p95 **17.1 s**.
- **Operations:** all 660 report rows were correct, with no missing, wrong or extra rows.

Both targets were met in this run. The full output is in the notebook.

## Screenshots

The three Spark UI screenshots still need to be captured. Run `docker compose -f docker-compose.yml -f compose.local.yml up -d` in `Exc_8`, open `solution/exercise8.ipynb` in Jupyter, and rerun the check. Before closing the kernel, save the screenshots as `ui-runs.png`, `ui-delay.png` and `ui-state.png`.
