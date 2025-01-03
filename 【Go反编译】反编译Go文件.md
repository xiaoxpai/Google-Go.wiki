## Go 反编译工具：

`go tool objdump` ：这是 Go 自带的工具，可以用来反汇编 Go 编译后的二进制文件。它可以显示汇编代码，以便了解底层实现。
使用方法：
```sh
go build -o myprogram myprogram.go
go tool objdump -s main.main myprogram
```

这将反汇编 myprogram 并显示 main.main 函数的汇编代码。

```go
\go\src\grettings-1\test> go build -o TestDB TestDB.go      
\go\src\grettings-1\test> go tool objdump -s main.main TestDB   
TEXT main.main(SB) /go/src/grettings-1/test/TestDB.go
  TestDB.go:5           0x499ba0                493b6610                CMPQ SP, 0x10(R14)
  TestDB.go:5           0x499ba4                0f86cc000000            JBE 0x499c76
  TestDB.go:5           0x499baa                55                      PUSHQ BP
  TestDB.go:5           0x499bab                4889e5                  MOVQ SP, BP
  TestDB.go:5           0x499bae                4883ec58                SUBQ $0x58, SP
  TestDB.go:6           0x499bb2                488d15c7950000          LEAQ runtime.types+37248(SB), DX
  TestDB.go:6           0x499bb9                4889542438              MOVQ DX, 0x38(SP)
  TestDB.go:6           0x499bbe                4c8d05737d0400          LEAQ runtime.buildVersion.str+16(SB), R8
  TestDB.go:6           0x499bc5                4c89442440              MOVQ R8, 0x40(SP)
  print.go:314          0x499bca                488b1d37d60c00          MOVQ os.Stdout(SB), BX
  print.go:314          0x499bd1                488d0510830400          LEAQ go:itab.*os.File,io.Writer(SB), AX
  print.go:314          0x499bd8                488d4c2438              LEAQ 0x38(SP), CX
  print.go:314          0x499bdd                bf01000000              MOVL $0x1, DI
  print.go:314          0x499be2                4889fe                  MOVQ DI, SI
  print.go:314          0x499be5                e81697ffff              CALL fmt.Fprintln(SB)
  TestDB.go:7           0x499bea                90                      NOPL
  TestDB.go:12          0x499beb                440f117c2448            MOVUPS X15, 0x48(SP)
  TestDB.go:12          0x499bf1                488d0531160200          LEAQ go:string.*+657(SB), AX
  TestDB.go:9           0x499c75                c3                      RET
  TestDB.go:5           0x499c76                e86504fdff              CALL runtime.morestack_noctxt.abi0(SB)
  TestDB.go:5           0x499c7b                0f1f440000              NOPL 0(AX)(AX*1)
  TestDB.go:5           0x499c80                e91bffffff              JMP main.main(SB)
```

---


![Google-Go-第 1 页](https://github.com/user-attachments/assets/684c04f7-f646-4569-85bb-e78cdea0e8fe)


