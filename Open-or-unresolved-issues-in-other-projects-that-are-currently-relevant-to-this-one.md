This project depends on or makes use of several other projects in the open source ecosystem as well as certain proprietary platforms. Helping to resolve the following issues in those projects and services would be valuable for this project.

### [AWS](https://aws.amazon.com)

The Litter Map backend service is deployed in the AWS cloud.

- [Cannot change Lambda architecture without providing a new zip file](https://repost.aws/questions/QUe69VPTSHS3mVnJj9KL-12w/bug-cannot-change-lambda-architecture-without-providing-a-new-zip-file-in-the-management-console)

  This would be convenient when manually testing Lambda functions, particularly when the code package can be [built](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/manage#L445) for either CPU architecture 

- [S3 bucket static website hosting requires an index document value, even if it's just one space](https://repost.aws/questions/QUPjB99WpbQOObmYA5zhd9Mw/bug-s-3-bucket-static-website-hosting-requires-an-index-document-value-even-if-its-just-one-space-when-set-in-the-management-console)

  This would remove the absolute necessity to specify a default "index document" [object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/uploading-downloading-objects.html) when configuring an S3 bucket to have a static website hosting interface (in a situation such as [this one](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/stack.yml#L712), however this item applies to configuring it directly in the [S3 management console](https://s3.console.aws.amazon.com/s3/))

### [AWS SAM CLI](https://github.com/aws/aws-sam-cli)

SAM CLI is used for deploying the [serverless](https://www.fortinet.com/resources/cyberglossary/serverless-computing) [stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html) to the AWS cloud.

- [#2717](https://github.com/aws/aws-sam-cli/issues/2717#issuecomment-1276935998)

  Having this solved will make it easy to move the stack [template](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/stack.yml) to a subdirectory within this project

- [#3244](https://github.com/aws/aws-sam-cli/issues/3244)

  Having this implemented will help guard against invalid stack parameter values during deployment

### [AWS SDK for C++](https://github.com/aws/aws-sdk-cpp)

The image scaling function is implemented in C++ and [uses](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/main.cpp#L51) the AWS SDK for C++ to communicate with other resources deployed in the AWS cloud.

- [#1910](https://github.com/aws/aws-sdk-cpp/issues/1910#issuecomment-1221434378)

  This prevents the C++ [build environment](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/build-environments/cpp/Dockerfile) for the image scaling function from functioning properly without special [modification](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/build-environments/cpp/Dockerfile#L31-L34)

- [#2089](https://github.com/aws/aws-sdk-cpp/issues/2089)

  This issue causes the [image scaling](https://github.com/littermap/littermap-aws-backend/tree/master/functions/scale-image) function to [hang](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/handler.cpp#L241) and time out instead of returning a "not found" response if the source image isn't found in the S3 bucket

### [AWS C++ Lambda runtime](https://github.com/awslabs/aws-lambda-cpp)

The image scaling Lambda function is [implemented](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/main.cpp#L73) on top of this runtime.

- [#124](https://github.com/awslabs/aws-lambda-cpp/issues/124#issuecomment-1371254135)

  Moving the C++ Lambda build environment docker image from [Alpine 16.2](https://github.com/littermap/littermap-aws-backend/blob/b2c0fa311e983add3ba0c8bc49333950c7ff3e32/build-environments/cpp/Dockerfile#L7) to Alpine 17 will need to have this issue resolved in the [AWS C++ Lambda Runtime](https://github.com/littermap/littermap-aws-backend/blob/b2c0fa311e983add3ba0c8bc49333950c7ff3e32/build-environments/cpp/Dockerfile#L63)

- [#170](https://github.com/awslabs/aws-lambda-cpp/issues/170)

  This will make it possible to choose whether building a C++ Lambda function produces a zip file or plain files

### [Discord](https://discord.com)

We use Discord as a public chat server for talking about this project. Join us on [Discord](https://discord.gg/JvEQMSQaYr).

- [Requested feature: ability to merge channels](https://support.discord.com/hc/en-us/community/posts/360032701912-Channel-Merging)

  This would enable the ability to merge the history of one channel with the history of another

- [Requested feature: Support markdown hyperlinks in messages](https://support.discord.com/hc/en-us/community/posts/360038398572-Hyperlink-Markdown)

  This would enable people to post links that don't look like raw URLs