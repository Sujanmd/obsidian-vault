first export creds then

```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 914888343667.dkr.ecr.us-east-1.amazonaws.com 
```

```
docker tag prp-assembler-base:v0.14.1  914888343667.dkr.ecr.us-east-1.amazonaws.com/prp/assembler:base-v0.14.1
```

```
docker push 914888343667.dkr.ecr.us-east-1.amazonaws.com/prp/assembler:base-v0.14.1
```
