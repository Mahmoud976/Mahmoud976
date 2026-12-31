# Mahmoud Saleh

Data engineer and embedded software engineer. I build pipelines that refuse bad data, and the firmware at the other end of them.

I'm a data engineer at Etisalat Egypt (e&) on a project-based contract, where I reconciled ~300M customer records and surfaced a ~3% error rate that is being driven to zero. Before that: freelance pipelines over 8 sources and ~25M records, and NTI's 420-hour Big Data Engineering program.

### Data engineering

**Mizan, a medallion lakehouse that runs on one laptop** ([repo](https://github.com/Mahmoud976/mizan-lakehouse) | [live dashboard](https://raw.githack.com/Mahmoud976/mizan-lakehouse/main/docs/demo/index.html)). Three incremental sources (Postgres, REST API, scheduled files) through four Airflow DAGs and Spark, bronze to gold, 6 dimensions and 3 facts, 11 marts, and 40 data-quality checks that stop the run instead of logging a warning. The same SQL runs on DuckDB and Spark, and CI asserts the two agree.

**TelcoPulse** ([repo](https://github.com/Mahmoud976/Telco_Pulse_V1)). A distributed telecom platform on six laptops, built in ten days as team lead: Spark batch and Kafka to ClickHouse streaming over 31.9M RAN records from 279 base stations across 2G, 4G and 5G, with Superset dashboards and rule-based anomaly detection.

**retail-sales-dwh** ([repo](https://github.com/Mahmoud976/retail-sales-dwh) | [live dashboard](https://raw.githack.com/Mahmoud976/retail-sales-dwh/main/docs/index.html)). 1.07M messy invoice lines into a Kimball star schema in DuckDB: an SCD2 product dimension, six marts, 16 quality checks and a Power BI report.

**airline-dwh** ([repo](https://github.com/Mahmoud976/airline-dwh) | [live dashboard](https://raw.githack.com/Mahmoud976/airline-dwh/main/docs/index.html)). One month of US BTS flight data (547,271 flights, 15 carriers, 334 airports) modelled three ways: transaction, periodic snapshot and accumulating snapshot facts over conformed dimensions, with 21 checks.

**sql-server-ssas-warehouse** ([repo](https://github.com/Mahmoud976/sql-server-ssas-warehouse) | [live dashboard](https://raw.githack.com/Mahmoud976/sql-server-ssas-warehouse/main/docs/index.html)). The same retail warehouse on the Microsoft stack: T-SQL star schema, SSIS load design, SSAS tabular model and DAX measures, with every statement parsed and the views executed in CI, no SQL Server licence needed.

### Embedded and IoT

- **OTA updates for a commercial IoT smart switch** (ESP8266, C/C++): a signed dual-slot bootloader, ECDSA-signed images over MQTT with TLS, automatic rollback, and the Python release tooling, validated on real hardware.
- **Custom-RTOS** ([repo](https://github.com/Mahmoud976/Custom-RTOS)): a preemptive RTOS kernel for ARM Cortex-M3 written from scratch, with an O(1) priority scheduler, PendSV context switching, mutexes and FIFO queues.
- Bare-metal drivers for STM32, AVR and PIC18F written from the reference manual: startup code, linker scripts, register-level MCAL and ECUAL layers, no vendor HAL.

### Stack

Data: Python, SQL, PySpark, Airflow, Kafka, DuckDB, PostgreSQL, SQL Server and T-SQL, SSAS, ClickHouse, Power BI, Docker, GitHub Actions.
Embedded: C, C++, ARM Cortex-M, AVR, PIC18F, FreeRTOS, MQTT, UART, SPI, I2C, CAN.

NTI Big Data Engineering (420 hours), Huawei HCIA Big Data, BSc Computer Science and Information Technology, Tanta University.

[LinkedIn](https://www.linkedin.com/in/mahmoud-m-saleh/) | Open to data engineering and embedded/IoT roles.
