Question 1
The reason why average is usaally lower then the latency for p95 is because of average altency includes all the latency from every user request and make a average on it, while the p95 latncy has sift through the request for like 95 % of the fast user, so it show the lowest 5% latency of the user taht encounter real latency. Usually we put the p95 and p99 into the slo. This is because this two can help to describe the app real latency that the user is facing.

Question 2
When changing the status code from 201 to 200, there is one check fail, and then the check succeed rate drop to 89%. When i change the threshold to p95 < 10, the threshold trip and then it fail on the http_req_duration. The threshold will fail the piepeline because the the pipeline only decide to proceed or fail by the processe exit code and only a crossed threshold will produced a exit non-zero 99 exit. 

Question 3 
Fast, frequent endpoints mask a slow, important one. The home page fires 3 requests per iteration and is tiny; ratings fire less often. All those fast samples pull the global p95 down, so one genuinely slow endpoint can be well over its own acceptable limit while the global p95 still passes. A per-endpoint threshold catches that endpoint on its own terms.

Different endpoints deserve different targets. A static GET / should be far faster than a POST /api/pizza that does real computation and a DB write. A single global number has to be loose enough for the slowest endpoint, which makes it uselessly generous for the fast ones. Per-endpoint thresholds let you hold each endpoint to a budget that fits it — that's why the exercise sets GET / at p99<100 ms but POST /api/pizza at p95<300 ms.

Question 4
