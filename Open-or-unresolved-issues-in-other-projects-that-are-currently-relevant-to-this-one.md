This project depends on or makes use of several other projects in the open source ecosystem. Helping to resolve the following issues in those projects would be valuable for this project.

### [AWS SAM CLI](https://github.com/aws/aws-sam-cli)

SAM CLI is used for deploying the serverless stack to the AWS cloud.

- [#2717](https://github.com/aws/aws-sam-cli/issues/2717#issuecomment-1276935998)

  Having this solved will make it easy to move the stack [template](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/stack.yml) to a subdirectory within this project

- [#3244](https://github.com/aws/aws-sam-cli/issues/3244)

  Having this implemented will help guard against invalid stack parameter values during deployment

### [AWS SDK for C++](https://github.com/aws/aws-sdk-cpp)

The image scaling function is implemented in C++ and [uses](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/main.cpp#L51) the AWS SDK for C++ to communicate with other resources deployed in the AWS cloud.

- [#1910](https://github.com/aws/aws-sdk-cpp/issues/1910#issuecomment-1221434378)

  This prevents the C++ build environment for the image scaling function from functioning properly without special [modification](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/build-environments/cpp/Dockerfile#L31-L34)

- [#2089](https://github.com/aws/aws-sdk-cpp/issues/2089)

  This issue causes the [image scaling](https://github.com/littermap/littermap-aws-backend/tree/master/functions/scale-image) function to [hang](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/handler.cpp#L241) and time out instead of returning a "not found" response if the source image isn't found in the S3 bucket

### [AWS C++ Lambda runtime](https://github.com/awslabs/aws-lambda-cpp)

The image scaling Lambda function is [implemented](https://github.com/littermap/littermap-aws-backend/blob/1b16f497497bf44da07823314ee00da6207942a6/functions/scale-image/src/main.cpp#L73) on top of this runtime.

- [#170](https://github.com/awslabs/aws-lambda-cpp/issues/170)

  This will make it possible to decide whether building a C++ Lambda function produces a zip file or plain files