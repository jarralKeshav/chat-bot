# chat-bot
A very simple Chat bot using the spring AI

used the Nvidia nim api from [NVIDIA](https://build.nvidia.com/models)

Backend stream in windows works with:
basic : curl.exe -X POST -G "http://localhost:8080/chat" --data-urlencode "message=<YOUR MESSAGE>"
stream: curl.exe -N --get "http://localhost:8080/stream" --data-urlencode "message=<YOUR MESSAGE>"


#Starting the app
In the same terminal set the env. for the Nvidia nim api key using this command:

  $env:NVIDIA_API_KEY="nvapi-*****"

Check if this is set:

  echo $env:NVIDIA_API_KEY   

In the same terminal start the spring-boot java app using this :

  .\mvnw spring-boot:run

In another teminal run the commands :

  Backend stream in windows works with:
    Basic : curl.exe -X POST -G "http://localhost:8080/chat" --data-urlencode "message=<YOUR MESSAGE>"
    Stream: curl.exe -N --get "http://localhost:8080/stream" --data-urlencode "message=<YOUR MESSAGE>"



