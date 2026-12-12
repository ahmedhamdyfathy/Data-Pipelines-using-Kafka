# Data Pipelines using Kafka

A small streaming ETL pipeline: a Python producer simulates vehicles passing toll plazas and publishes each event to a Kafka topic, and a Python consumer reads the stream, reformats the timestamp and loads every event into MySQL.

## How it works

```
toll_traffic_generator.py  ──►  Kafka topic "toll"  ──►  streaming_data_reader.py  ──►  MySQL (tolldata.livetolldata)
```

- **`toll_traffic_generator.py`** – produces random events (`timestamp, vehicle_id, vehicle_type, plaza_id`) to the `toll` topic.
- **`streaming_data_reader.py`** – consumes the topic, converts the timestamp to `YYYY-MM-DD HH:MM:SS` and inserts each row into the `livetolldata` table.

## Tech

Python · Apache Kafka (kafka-python) · MySQL (mysql-connector-python)

## Run it

1. Start ZooKeeper and Kafka, then create the topic:
   ```bash
   bin/kafka-topics.sh --create --topic toll --bootstrap-server localhost:9092
   ```
2. Create the database and table in MySQL:
   ```sql
   CREATE DATABASE tolldata;
   USE tolldata;
   CREATE TABLE livetolldata (
       timestamp DATETIME, vehicle_id INT, vehicle_type CHAR(15), toll_plaza_id SMALLINT
   );
   ```
3. Install the Python packages and set your database credentials as environment variables:
   ```bash
   pip install kafka-python mysql-connector-python
   export MYSQL_USER=root
   export MYSQL_PASSWORD=your_password
   ```
4. Run the producer and the consumer in two terminals:
   ```bash
   python toll_traffic_generator.py
   python streaming_data_reader.py
   ```

Screenshots of each step are in [`Snapshots_Results/`](Snapshots_Results).
