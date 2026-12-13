# Member 4 final report contributions

These passages complete Erioluwa’s assigned final-report sections. Reference numbers match the supplied final-report draft.

## Section 2.2 Related work

Smith [3] compared four implementations of a Lambda pipeline that hashed incoming records and wrote the results to DynamoDB. Rust used the fewest billed units per call in that benchmark. Scala needed 512 MB to finish, while Rust, Python and TypeScript ran at 128 MB. That difference matters when comparing the languages because increasing a Lambda function’s memory allocation also gives it more CPU time [2].

Lu [4] describes a trade-off in choosing a runtime. A quick startup matters when a short function has to start cold, while execution speed matters more as the handler does more work. AWS also recommends benchmarking a function on both x86_64 and arm64 when moving between architectures [5]. Its runtime guide lists the operating system paired with each language version [6]. We used Python 3.12 on x86_64 for all three workloads so a change in runtime or architecture could not explain a difference between them.

Those sources leave open a question about our three workloads. When one request takes longer than another, how much of the difference comes from time spent executing inside Lambda? We matched each client request to its Lambda log entry to answer that question. On the same deployment, we varied memory for all three workloads and user count for the CPU workload, then compared workloads at a common setting. Repeating the 11 configurations across three rounds let us report run-to-run variation and put 95% confidence intervals on the differences in mean response time.

## 4.5 RQ3: Workload Type

This section compares the api, cpu, and data workloads at 1024 MB and three concurrent users. Each configuration was tested in three rounds, with a 30-second warm-up followed by a 120-second measurement window. The results are averages of the three run summaries.

![Graph 4: Mean response time by workload](figures/graph4_response_by_workload.png)

Fig. 4. Mean response time by workload at 1024 MB and three VUs (three-round averages). The y-axis is logarithmic.

![Graph 5: Successful throughput by workload](figures/graph5_throughput_by_workload.png)

Fig. 5. Successful throughput by workload at 1024 MB and three VUs (three-round averages).

Figure 4 shows a clear ordering in mean response time: api responds in 34.7 ms, data in 756.4 ms, and cpu in 1,203.1 ms. At the same memory and load, api is about 22 times faster than data and 35 times faster than cpu.

Figure 5 shows the same ordering for successful throughput. The api workload achieves 85.97 requests/s, compared with 3.98 requests/s for data and 2.49 requests/s for cpu. Because each user sends another request as soon as the previous one finishes, shorter response times let more requests complete within the measurement window. These values represent throughput with three users, not maximum system capacity.

Table 10. Mean execution time and overhead by workload (1024 MB, 3 VUs), averaged across three rounds

| Workload | Execution (ms) | 95% CI exec. (ms) | Overhead (ms) | 95% CI overhead (ms) |
| --- | --- | --- | --- | --- |
| api | 1.6 | [1.30, 1.89] | 33.1 | [26.83, 39.35] |
| cpu | 1,168.5 | [1,115.88, 1,221.11] | 34.6 | [18.87, 50.40] |
| data | 718.0 | [608.81, 827.27] | 38.4 | [10.21, 66.55] |

Table 10 shows where the bottleneck was for each workload. The api handler ran for only 1.6 ms of a 34.7 ms response. The remaining 33.1 ms (95.4%) was overhead, which includes the network round trip and the Lambda front end. Our measurements group those delays together. For cpu and data, execution inside Lambda took up 97.1% and 94.9% of the response time, respectively.

The data handler sorted, filtered and aggregated 300,000 records on each request. That takes substantial computation even when the records fit comfortably in memory. Across all data runs, peak memory use was about 132 MB, well below our smallest allocation of 512 MB. Lambda also gives a function more CPU time at higher memory settings [2], which is consistent with the speedup we saw. How the handler would perform close to its memory limit is still an open question.

At 1024 MB and three users, api was faster than data in every round, and data was faster than cpu. Table 11 compares the mean response times from the three runs per workload. For api minus data, the difference was −721.73 ms (95% CI −850.44 to −593.03 ms, p = 0.0017). For data minus cpu, it was −446.71 ms (95% CI −554.02 to −339.40 ms, p = 0.0009). Both intervals fall below zero, and both differences remain significant after the Holm correction for the six planned comparisons.

## Section 6 Individual contribution

Erioluwa: Analysed per_config.csv and generated the response-time and throughput graphs comparing the api, cpu, and data workloads at 1024 MB and three concurrent users. Created the execution-versus-overhead table and wrote the RQ3 results and discussion. Interpreted the two RQ3 comparisons in Table 11 and used Table 10 to explain where each workload spent its time. Discussed why the data workload left memory pressure untested. Reviewed Smith [3], Lu [4] and the AWS documentation [5], [6], and wrote the closing paragraph of Section 2.2.

## References used

[2] Amazon Web Services, “Configure Lambda function memory,” AWS Lambda Developer Guide. [Online]. Available: <https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html>

[3] T. Smith, “AWS Lambda benchmarking: Performance testing and insights,” Xebia Engineering, Jun. 24, 2026. [Online]. Available: <https://xebia.com/blog/aws-lambda-benchmarking/>

[4] H. Lu, “Choosing and managing runtimes in Lambda functions in AWS Lambda: Runtimes and performance,” Orchestra, Oct. 25, 2023. [Online]. Available: <https://www.getorchestra.io/guides/choosing-and-managing-runtimes-in-lambda-functions-in-aws-lambda-runtimes-and-performance>

[5] Amazon Web Services, “Selecting and configuring an instruction set architecture for your Lambda function,” AWS Lambda Developer Guide. [Online]. Available: <https://docs.aws.amazon.com/lambda/latest/dg/foundation-arch.html>

[6] Amazon Web Services, “Lambda runtimes,” AWS Lambda Developer Guide. Accessed: Oct. 2, 2026. [Online]. Available: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html>

## Statistical provenance and validation

Statistics use the existing [final comparisons](https://github.com/erioluwao/SENGG533-project/blob/5d8901218c520a9e87879694bfe1a3b6297ba036/analysis/final_comparisons.csv) and [paired sensitivity results](https://github.com/erioluwao/SENGG533-project/blob/5d8901218c520a9e87879694bfe1a3b6297ba036/analysis/final_paired_sensitivity.csv) on main. The run is the unit of analysis; requests are not treated as independent repetitions. Existing scripts and tests reproduced these results without changing source measurements.

No new references are introduced. Smith and Lu are practitioner sources; AWS documents platform behaviour. The gap is scoped to this experiment rather than a claim that no prior work studies these factors together. Other members’ report assignments remain theirs.
