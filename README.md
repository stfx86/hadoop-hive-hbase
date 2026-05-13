# st0f/hadoop-hive-hbase

Everything you need to practice Big Data — Hadoop, Hive, HBase, Sqoop, and MySQL — pre-configured and ready to use in one container. No build required.

> New to Docker? Get started [here](https://docs.docker.com/get-started/).

---

## Install

```bash
docker pull st0f/hadoop-hive-hbase
```

---

## First Run

```bash
docker run -d --name bigdata \
  -p 9870:9870 -p 8088:8088 \
  -p 9000:9000 -p 3306:3306 \
  st0f/hadoop-hive-hbase
```

Wait 15 seconds for all services to start, then open a shell:

```bash
docker exec -it bigdata bash
```

---

## Stop

```bash
docker stop bigdata
```

---

## Resume

```bash
docker start bigdata
```

---

## Ports

| Port | Service              |
|------|----------------------|
| 9870 | HDFS NameNode UI     |
| 8088 | YARN ResourceManager |
| 9000 | HDFS RPC             |
| 3306 | MySQL                |

---

## MySQL Credentials

| User    | Password   |
|---------|------------|
| `sqoop` | `sqoop123` |

---

## Stack

| Component | Version |
|-----------|---------|
| Ubuntu    | 22.04   |
| Java      | 11      |
| Hadoop    | 3.3.6   |
| MySQL     | 8.0     |
| Sqoop     | 1.4.7   |
| Hive      | 3.1.3   |
| HBase     | 2.4.17  |
# hadoop-hive-hbase
