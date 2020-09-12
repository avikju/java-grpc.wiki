# Java - GRPC
1. How does it work ?

GRPC has two parts - Server and Client

## GRPC Server:
1. In GRPC Server, we have proto files. Proto files are Google Protocol Buffer files which will containt the specifics of service endpoint methods. These proto files are written according to a schema langugage ("proto3")
2. In GRPC server, we run maven plugin to create Java files from that proto file
3. We implement the services

## GRPC Client:
1. Same Proto file is shared with the client (Java/Some other language)
2. Generate the client's langugage sepecific file from the proto file (like we did in Server project)
3. Write a client class, where make call to the generated file (service)
4. Start the GRPC server by runnin the main class
5. Now, GRPC client will get data from server, (using the client code)

![GRPC System Design](https://github.com/avikju/java-grpc/blob/master/grpc.jpg)

See also:
* [GRPC vs REST](https://medium.com/@sankar.p/how-grpc-convinced-me-to-chose-it-over-rest-30408bf42794)