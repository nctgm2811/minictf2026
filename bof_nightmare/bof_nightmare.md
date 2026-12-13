# Bof nightmare
## Source code:
```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  setvbuf(stdin, 0, 2, 0);
  setvbuf(_bss_start, 0, 2, 0);
  puts("================================");
  puts("        Welcome to KCSC");
  puts("     miniCTF 2026 - NIGHTMARE");
  puts("================================");
  challenge();
  return 0;
}
int challenge()
{
  char v1[48]; // [rsp+0h] [rbp-30h] BYREF

  puts("[ KCSC miniCTF - NIGHTMARE ]");
  puts("Congratulations! You defeated the warmup. Now, welcome to the nightmare.");
  printf("> ");
  gets(v1);
  printf("\nYou entered: %s\n", v1);
  return puts("Nice try... but this is only the beginning. The nightmare is still waiting for you!");
}
```
## Bug
Bài này một dạng buffer overflow nâng cao.Ta có thể thấy rất rõ bug tại gets cho phép ta nhập vào vô hạn byte.Kèm với đó là bài chẳng cho dữ kiện gì nữa mục đích là yêu cầu ta dùng các gadget cho sẵn của bài và tận dụng lun những lệnh asm trong bài để control và getshell.Đương nhiên là gadget không có quá nhiều và có sẵn những gadget quan trọng như pop rdi cho ta đâu
<img width="1233" height="1429" alt="image" src="https://github.com/user-attachments/assets/5225c82b-f4b6-4362-8d48-281d41b71bd3" />

