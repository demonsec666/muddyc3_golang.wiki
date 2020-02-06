#  mac osx 
 CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build  -ldflags "-s -w"  main.go

 CGO_ENABLED=0 GOOS=linux GOARCH=amd64   go build  -ldflags "-s -w"  main.go

 go build  -ldflags "-s -w" -o muddyc3 main.go

# linux
go build  -ldflags "-s -w" -o muddyc3 main.go

GO_ENABLED=0 GOOS=darwin  GOARCH=amd64  go build main.go

CGO_ENABLED=0 GOOS=windows  GOARCH=amd64  go build main.go


# windows
SET  CGO_ENABLED=0
SET GOOS=darwin
SET GOARCH=amd64
go build main.go

SET CGO_ENABLED=0
SET GOOS=linux
SET GOARCH=amd64
go build main.go