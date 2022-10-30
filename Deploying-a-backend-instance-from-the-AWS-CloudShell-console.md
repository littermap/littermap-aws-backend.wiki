The AWS [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/) console makes it possible to deploy the backend simply from a web browser logged into an AWS account.

The CloudShell console consists of a remote [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/faqs/) environment with tools such as [git](https://git-scm.com), [aws cli](https://docs.aws.amazon.com/cli/latest/userguide/) and [sam](https://github.com/aws/aws-sam-cli#aws-sam-cli) already [installed](https://docs.aws.amazon.com/cloudshell/latest/userguide/working-with-aws-cli.html) and the AWS credentials are implicitly provided by the environment (run: `aws configure list`).

In order for `sam build` to work, you need to install the [yarn](https://yarnpkg.com) package manager (due to its [role](https://github.com/littermap/littermap-aws-backend/search?q=yarn) in preparing artifacts for deployment):

```
npm i -g --prefix ~/.local yarn
```

Clone the backend repo:

```
git clone git@github.com:littermap/littermap-aws-backend.git
cd littermap-aws-backend/
```

Initialize the deployment config:

```
./init-config
```

Download the [latest](https://github.com/littermap/littermap-aws-backend/discussions/4#discussioncomment-3844287) build of the image scaling Lambda function:

```
wget -P functions/scale-image/build/ <link-to-latest-zip>
```

Now you can:

```
sam build
sam deploy -g
```

Keep in mind that the persistent storage is [recycled](https://docs.aws.amazon.com/cloudshell/latest/userguide/limits.html#persistent-storage-limitations) 120 days after the last session.