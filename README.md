# healthcare
health care project


## Example Code

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()
df = spark.read.table("main.healthcare.patient_data")
df = df.dropna(subset=["patient_id", "admission_date"])
df = df.withColumn("length_of_stay", 
                   F.datediff("discharge_date", "admission_date"))
summary = df.groupBy("diagnosis_code").agg(
    F.count("patient_id").alias("patient_count"),
    F.avg("length_of_stay").alias("avg_stay_days"))
sorted_summary = summary.orderBy(F.desc("patient_count"))
sorted_summary.display()
``` 
