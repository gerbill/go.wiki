Install entr util  
On mac with brew:
```bash
brew install entr
```

Then change to root directory of your web server project and use command:  
```bash
find . -name "*.go" | entr -r go run .
```