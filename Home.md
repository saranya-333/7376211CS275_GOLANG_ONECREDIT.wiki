Welcome to the 7376211CS275_GOLANG_ONECREDIT wiki!

# GO INSTALLATION
* Downloaded the msi file of go language for windows operating system from [go_dev](https://go.dev/doc/install )
* Installed the go language accepting the terms and conditions
* Add the go path in system environment variable
* In Visual Studio code, installed the go extension
* All is set, now we can code in file name struct.go
* Initialize the go module using command go mod init example
* Run the file using command go run filename.go or build the file using “go build” command  and type “filename.exe”

***
Sample program 


<img width="669" alt="sample" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/f5dd62ed-ecba-4aa5-a4e4-a0f4ab3aec6a">

output

<img width="445" alt="output1" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/3cb3036f-6666-49c8-8541-b39f0bfac7d8">


* Ensured Docker desktop and Postman installation 


<img width="956" alt="postman" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/a45419cf-a942-4e13-bdb2-a57d81bf1aba">

<img width="955" alt="docker" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/85404930-b9ff-44d5-930d-2387adb95f5c">


* Created Go program for HTTP server in GO language and ran the program in localhost 
* Used Postman as it is a API tool and keeps history of requests.


<img width="959" alt="name" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/d59cddd6-653f-4fb8-a90d-92b0c9edebd0">

<img width="954" alt="Screenshot 2024-05-05 185928" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/a61ebb38-0106-4604-909c-542617942075">


## Creating image in DOCKER

* In the directory,create a docker file which contains information how to build image.
* build the image using cmd --->"_docker build . -t image_name:tag_"
 
<img width="955" alt="Screenshot 2024-05-05 150618" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/ece870a9-b5c8-41f5-81c8-457dd840309a">

* To reduce image size , only binary file is copied from previous stage

<img width="951" alt="Screenshot 2024-05-05 182659" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/d86a7e35-0027-47b9-a905-200896920a85">

To view the list of -->'docker images' and for container -->'docker ps'

TO push the image in docker type the follwing cmd
--> docker login
--->docker push image_name:tag

<img width="959" alt="docker image" src="https://github.com/saranya-333/7376211CS275_GOLANG_ONECREDIT/assets/102480224/be3bc4df-1cec-43ae-82e4-32d0c42c5d15">














