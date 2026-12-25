.RECIPEPREFIX = >
EXE = HttpServer.exe
all:
> g++ -std=c++17 -pthread -o $(EXE) src/main.cpp src/ServerCLI.cpp src/HttpServer.cpp src/TcpServerSocket.cpp src/WorkerPool.cpp src/HttpRequestParser.cpp src/RequestRouter.cpp src/FileStore.cpp -lws2_32
run: all
> ./$(EXE) --start
