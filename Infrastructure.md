This is a nice drawing describing the current infrastructure of Buzz:

![Current infra](https://user-images.githubusercontent.com/7913347/105522147-29939e00-5cdd-11eb-8a9d-bff3d89ad7b2.png)

Design remarks:
- All the resources run inside a VPC. This allows them to communicate without exposing any endpoint publicly.
- Buzz uses a container running on Fargate to act as reducer (HComb). This is one way among others to allow Lambdas to exchange data between each other. We believe it is the best solution to keep the latency of queries as low as possible. The drawback is that the container initialization time is quite long, which makes the first query very slow!