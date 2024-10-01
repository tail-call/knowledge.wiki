```asm
  push(%rbp)
  %rbp = %rsp
  push(%r13)
  push(%rax)
  %rbp[-0x10] = $0x0, 
  %rbp[-0x10] = %r13, 
  %eax = 0
  %edi = 0
  callq 0x10f5109f0
  %r13 = %rax
  %rdi = %r13
  main()
  %rsp += $0x8
  popq   %r13
  popq   %rbp
  retq
```