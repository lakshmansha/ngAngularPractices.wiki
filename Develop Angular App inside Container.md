Hi Friends, This is Lakshman here.

As part of the Series **"Angular Best Practices".**

Today, We will **Develop Angular App inside Container**.

## Pre-requisites:

The pre-requisites are

- Node.JS - [Click Here](https://nodejs.org/en/download/)
- Angular CLI - [Click Here](https://cli.angular.io/)
- Install Docker - [Click Here](https://www.docker.com/get-started)
- VS Code - [Click Here](https://code.visualstudio.com)
- Remote - Containers [Click Here](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

Once Install Docker & Node.JS install Angular CLI via NPM Package Manager.

## Implementation:

## Step 1: Setup Docker For Dev.

To Setup Docker for Angular App for Development, Please refer the below,

- Blog - [Click Here](https://angular-best-practices.blogspot.com/2021/04/dockerize-angular-app-for-dev.html)
- Video - [Click Here](https://www.youtube.com/watch?v=svOQ_GWLEhg)

As small Setups,

1. Copy the **DockerFile.dev** via [URL](https://github.com/lakshmansha/ngAngularPractices/blob/master/Dockerfile.dev)
2. Set Start Script as below
   ```json
   "start": "ng serve --host 0.0.0.0"
   ```
3. To Build run below command,
   ```powershell
   docker build -t <appN-name>:dev -f Dockerfile.Dev .
   ```
4. Run the Container use below command,
   ```powershell
   docker run -it --rm -p 9001:4200 -v ${PWD}/src:/usr/src/app/src --name <container-name> <app-name>:dev
   ```

## Step 2: Setup Remote Container.

Open VS Code Extensions, Search for Remote Container and Install it,

- After Installed, Able to view icon left-bottom as below,

  ![After Installed](https://1.bp.blogspot.com/-wMjUT4lCMXY/YKpgeiz8H-I/AAAAAAAABEs/xsWSAfFa14obUpexfbApX75HfuXrgHl2wCLcBGAsYHQ/s320/Select%2BRemote%2BOptions.png)

- Once you Click on it, It will pop-up option as below,

  ![Select Attach Running Container](https://1.bp.blogspot.com/-9f8-u3xXzsc/YKpgd8-dweI/AAAAAAAABEo/nUZFj0NdWhMXz1VrHpML-FUzaBXdRFmNgCLcBGAsYHQ/s320/Select%2BAttach%2Bto%2BRunning%2BContainer.png)

- Select your Angular App Container as below,

  ![Select Your Container](https://1.bp.blogspot.com/-JsJgSqigvS8/YKpgfPe-ZpI/AAAAAAAABEw/q6XWkWKl5W0PfZMNCFsuJFzLAIFe76Y-gCLcBGAsYHQ/s320/Select%2BYour%2BContainer.png)

- Then Open App Folder in VS Code Explorer will show as below,

  ![Open Windows with Container](https://1.bp.blogspot.com/-ISzjZBqCvJI/YKpgd6-VbCI/AAAAAAAABEk/7fazaurQGW0pgjYESJg7IKvpRZwdJ5OTwCLcBGAsYHQ/s320/Open%2BNew%2BWindow%2Bwith%2BContainer.png)

- Start Coding in Angular App,

NOTE: Your Code change in **Src** Folder only will be affected on Main Code Base. All other Changes need to implement manually, such as Added Option New NPM Package won't affect.

If you need to install NPM Package add that package information in **package.json** file, then rebuild the Docker Image and Run it.

On Every Source code change inside container it will reload the App in browser.

You may also access to **source** on GitHub by [Click
Here](https://github.com/lakshmansha/ngAngularPractices/tree/service-resolver)

On-road head, we will discuss a lot of things.

Looking forward to your comments and share your feedback.

Until that, I am Lakshman, Signing Off.
