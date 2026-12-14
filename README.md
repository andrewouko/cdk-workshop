# CDK workshop

My working copy of the [AWS CDK workshop](https://cdkworkshop.com/) in TypeScript: a Lambda behind API Gateway, a reusable piece that counts hits per page in DynamoDB, and a pipeline that deploys it.

- [`lib/hitcounter.ts`](lib/hitcounter.ts): the reusable hit counter, tested in [`test/hitcounter.test.ts`](test/hitcounter.test.ts)
- [`lib/pipeline-stack.ts`](lib/pipeline-stack.ts): the deployment pipeline

```bash
npm install
npm test
npx cdk synth
```
