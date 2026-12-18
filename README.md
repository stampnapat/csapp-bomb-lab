# CS:APP Bomb Lab — รายงานการปลดชนวน

รายวิชา 204437 ความปลอดภัยระบบคอมพิวเตอร์

## สรุปคำตอบ

| ด่าน | ข้อมูลนำเข้า |
|---|---|
| Phase 1 | `Border relations with Canada have never been better.` |
| Phase 2 | `1 2 4 8 16 32` |
| Phase 3 | `0 207` |
| Phase 4 | `7 0` |
| Phase 5 | `ionefg` |
| Phase 6 | `4 3 2 1 6 5` |

ไฟล์ [`bomb/ans.txt`](bomb/ans.txt) รวมคำตอบทั้ง 6 บรรทัด ใช้ทดสอบได้ด้วยคำสั่ง `cd bomb && ./bomb ans.txt`

> หมายเหตุ: ทุกบรรทัดใน `ans.txt` ต้องมีการขึ้นบรรทัดใหม่ปิดท้าย เพราะ `read_line` จะตัดตัวอักษรสุดท้ายของบรรทัดทิ้ง ตรวจได้ด้วย `shell cat -A ans.txt` ใน GDB ซึ่งต้องเห็น `$` ท้ายทุกบรรทัด

---

## การเตรียมสภาพแวดล้อมและการสำรวจเบื้องต้น

```bash
uname -m            # x86_64
file bomb           # ELF 64-bit LSB executable, x86-64, ... with debug_info, not stripped
chmod +x bomb
objdump -d bomb > bomb.asm   # เก็บ assembly ทั้งไฟล์ไว้อ่าน
nm bomb | grep -E 'phase|func4|node'
strings bomb | less
```

**สิ่งที่พบ**

- `nm` แสดงฟังก์ชัน `phase_1` ถึง `phase_6` และยังมี `func4` รวมถึงสัญลักษณ์ข้อมูล `node1`–`node6` ทำให้รู้ตั้งแต่แรกว่ามีโครงสร้างข้อมูลแบบ linked list ซ่อนอยู่
- `bomb.c` แสดงว่า `main` เรียก `read_line()`, `phase_N(input)` และ `phase_defused()` ตามลำดับ ส่วนจุดที่ระเบิดคือการเรียก `explode_bomb`

**ตั้ง breakpoint กันระเบิดก่อนเริ่มทุกครั้ง**

```
(gdb) break explode_bomb
(gdb) break phase_N
(gdb) run ans.txt
```

ถ้าคำตอบผิด โปรแกรมจะหยุดที่ `explode_bomb` ก่อนระเบิดจริง แล้วใช้ `kill` เพื่อเริ่มใหม่ได้

ข้อตกลง x86-64 (System V) ที่ใช้อ่านโค้ด: อาร์กิวเมนต์ตัวที่ 1–6 ส่งผ่าน `%rdi, %rsi, %rdx, %rcx, %r8, %r9` และค่าที่ฟังก์ชันคืนกลับอยู่ใน `%rax`/`%eax` ดังนั้นเมื่อ `phase_N` เริ่มทำงาน `%rdi` จะชี้ไปที่สตริงที่เราพิมพ์

---

## Phase 1 — เปรียบเทียบสตริง

### Assembly

```asm
400ee0: sub    $0x8,%rsp
400ee4: mov    $0x402400,%esi          ; อาร์กิวเมนต์ที่ 2 = แอดเดรสคงที่
400ee9: call   401338 <strings_not_equal> ; strings_not_equal(input, 0x402400)
400eee: test   %eax,%eax
400ef0: je     400ef7                  ; คืนค่า 0 (เท่ากัน) → ผ่าน
400ef2: call   40143a <explode_bomb>
```

### แนวคิด

`%rdi` คือ input ของเรา ส่วน `%esi` ถูกกำหนดเป็นค่าคงที่ `0x402400` แล้วโค้ดเรียก `strings_not_equal` ซึ่งคืน 0 เมื่อสตริงสองตัวเท่ากัน **เงื่อนไขที่ต้องเป็นจริงคือ input ต้องตรงกับสตริงที่แอดเดรส 0x402400 ทุกตัวอักษร**

### คำสั่ง GDB

```
(gdb) disassemble phase_1
(gdb) x/s 0x402400
0x402400:	"Border relations with Canada have never been better."
```

`x/s` อ่านหน่วยความจำที่แอดเดรสนั้นออกมาเป็นสตริง C ซึ่งก็คือรหัสลับของด่านนี้

### คำตอบ

```
Border relations with Canada have never been better.
```

ผลทดสอบ: `Phase 1 defused. How about the next one?`

---

## Phase 2 — ลำดับตัวเลข 6 ตัว (ลูป)

### Assembly

```asm
400f02: mov    %rsp,%rsi
400f05: call   40145c <read_six_numbers>   ; อ่าน int 6 ตัวลง a[0..5] ที่ %rsp
400f0a: cmpl   $0x1,(%rsp)                 ; a[0] == 1 ?
400f0e: je     400f30
400f10: call   explode_bomb
400f30: lea    0x4(%rsp),%rbx              ; rbx = &a[1]
400f35: lea    0x18(%rsp),%rbp             ; rbp = &a[6] (จุดสิ้นสุด)
400f17: mov    -0x4(%rbx),%eax             ; eax = a[i-1]
400f1a: add    %eax,%eax                   ; eax = 2*a[i-1]
400f1c: cmp    %eax,(%rbx)                 ; a[i] == 2*a[i-1] ?
400f1e: je     400f25
400f20: call   explode_bomb
400f25: add    $0x4,%rbx                   ; i++
400f29: cmp    %rbp,%rbx
400f2c: jne    400f17
```

### แนวคิด

- `read_six_numbers` เรียก `sscanf` ด้วยรูปแบบที่ `0x4025c3` และจะระเบิดถ้าอ่านได้ไม่ถึง 6 ตัว (`cmp $0x5,%eax; jg`)
- ตัวแรกต้องเท่ากับ 1
- ลูปตั้งแต่ i = 1 ถึง 5 ตรวจว่า `a[i] == 2 * a[i-1]`

เมื่อแปลงเป็นภาษา C จะได้ประมาณนี้:

```c
if (a[0] != 1) explode_bomb();
for (int i = 1; i < 6; i++)
    if (a[i] != 2 * a[i-1]) explode_bomb();
```

ลำดับจึงเป็น 1, 2, 4, 8, 16, 32

### คำสั่ง GDB

```
(gdb) disassemble phase_2
(gdb) x/s 0x4025c3
0x4025c3:	"%d %d %d %d %d %d"
(gdb) break *0x400f0a          # หลัง read_six_numbers คืนค่า
(gdb) x/6dw $rsp               # ดูตัวเลข 6 ตัวที่อ่านเข้ามาบน stack
```

`x/6dw $rsp` แสดง int 6 ตัวบน stack ซึ่งยืนยันว่า `a[]` วางอยู่ที่ `%rsp` ตามที่วิเคราะห์ไว้

### คำตอบ

```
1 2 4 8 16 32
```

ผลทดสอบ: `That's number 2.  Keep going!`

---

## Phase 3 — switch / jump table

### Assembly

```asm
400f47: lea    0xc(%rsp),%rcx        ; &y
400f4c: lea    0x8(%rsp),%rdx        ; &x
400f51: mov    $0x4025cf,%esi        ; "%d %d"
400f5b: call   sscanf
400f60: cmp    $0x1,%eax             ; ต้องอ่านได้ > 1 ตัว
400f63: jg     400f6a
400f6a: cmpl   $0x7,0x8(%rsp)        ; x > 7 (unsigned) → ระเบิด
400f6f: ja     400fad
400f71: mov    0x8(%rsp),%eax
400f75: jmp    *0x402470(,%rax,8)    ; goto jumptable[x]
400f7c: mov    $0xcf,%eax            ; case 0: 207
...
400fbe: cmp    0xc(%rsp),%eax        ; y == ค่าของ case ?
400fc2: je     400fc9
400fc4: call   explode_bomb
```

### แนวคิด

- อ่านจำนวนเต็ม 2 ตัว คือ `x` และ `y`
- `ja` เป็นการเปรียบเทียบแบบ unsigned ทำให้ค่าติดลบกลายเป็นตัวเลขขนาดใหญ่ไปด้วย จึงต้องมี `0 ≤ x ≤ 7`
- `jmp *0x402470(,%rax,8)` คือ jump table ของ `switch(x)` แต่ละ entry ยาว 8 ไบต์
- แต่ละ case กำหนดค่าให้ `%eax` แล้วกระโดดไปเทียบกับ `y`

### คำสั่ง GDB

```
(gdb) x/s 0x4025cf
0x4025cf:	"%d %d"
(gdb) x/8gx 0x402470
0x402470:	0x0000000000400f7c	0x0000000000400fb9
0x402480:	0x0000000000400f83	0x0000000000400f8a
0x402490:	0x0000000000400f91	0x0000000000400f98
0x4024a0:	0x0000000000400f9f	0x0000000000400fa6
```

`x/8gx` แสดงเป้าหมายของการกระโดดทั้ง 8 case เมื่อจับคู่กับคำสั่ง `mov` ที่แอดเดรสเหล่านั้นจะได้ตาราง:

| x | ปลายทาง | ค่าที่ y ต้องเท่ากับ |
|---|---|---|
| 0 | 0x400f7c | 0xcf = **207** |
| 1 | 0x400fb9 | 0x137 = 311 |
| 2 | 0x400f83 | 0x2c3 = 707 |
| 3 | 0x400f8a | 0x100 = 256 |
| 4 | 0x400f91 | 0x185 = 389 |
| 5 | 0x400f98 | 0xce = 206 |
| 6 | 0x400f9f | 0x2aa = 682 |
| 7 | 0x400fa6 | 0x147 = 327 |

### คำตอบ

```
0 207
```

ทุกคู่ในตารางผ่านได้หมด เช่น `7 327` ก็ทดสอบแล้วว่าผ่าน

ผลทดสอบ: `Halfway there!`

---

## Phase 4 — ฟังก์ชัน recursive (func4)

### Assembly (phase_4)

```asm
40101a: mov    $0x4025cf,%esi        ; "%d %d" → x, y
401029: cmp    $0x2,%eax             ; ต้องอ่านได้ 2 ตัวพอดี
40102e: cmpl   $0xe,0x8(%rsp)        ; x <= 14 (unsigned)
401033: jbe    40103a
40103a: mov    $0xe,%edx             ; func4(x, 0, 14)
40103f: mov    $0x0,%esi
401044: mov    0x8(%rsp),%edi
401048: call   func4
40104d: test   %eax,%eax             ; ต้องคืนค่า 0
40104f: jne    401058 (explode)
401051: cmpl   $0x0,0xc(%rsp)        ; y ต้องเป็น 0
```

### Assembly (func4) แปลงเป็นภาษา C

```asm
400fd2: mov  %edx,%eax ; sub %esi,%eax     ; t = hi - lo
400fd6: mov  %eax,%ecx ; shr $0x1f,%ecx    ; ปัดการหาร 2 ของจำนวนลบให้เข้าหาศูนย์
400fdb: add  %ecx,%eax ; sar %eax          ; t /= 2
400fdf: lea  (%rax,%rsi),%ecx              ; mid = lo + t
400fe2: cmp  %edi,%ecx ; jle ...
```

```c
int func4(int x, int lo, int hi) {
    int mid = lo + (hi - lo) / 2;
    if (mid > x)  return 2 * func4(x, lo, mid - 1);
    if (mid < x)  return 2 * func4(x, mid + 1, hi) + 1;
    return 0;                              // mid == x
}
```

### แนวคิด

นี่คือ binary search บนช่วง [0, 14] ค่าที่คืนกลับเข้ารหัสเส้นทางที่เดินไป โดยเลี้ยวซ้ายได้ `2*r` และเลี้ยวขวาได้ `2*r+1` จะได้ 0 ก็ต่อเมื่อไม่เคยเลี้ยวขวาเลย

- mid แรก = 0 + 14/2 = **7** ถ้า x = 7 จะคืน 0 ทันที
- x ที่ได้ 0 ด้วยการเลี้ยวซ้ายอย่างเดียวคือ 7 → 3 → 1 → 0

ดังนั้น x ∈ {0, 1, 3, 7} และ y = 0

### คำสั่ง GDB

```
(gdb) disassemble func4
(gdb) break func4
(gdb) run ans.txt
(gdb) info registers rdi rsi rdx      # ครั้งแรก: rdi=7, rsi=0, rdx=14
(gdb) finish                          # Value returned is $1 = 0
```

`info registers` ยืนยันว่ามีการเรียก `func4(x, 0, 14)` ส่วน `finish` แสดงค่าที่คืนกลับ ซึ่งต้องเป็น 0

### คำตอบ

```
7 0
```

x อื่นที่ทำให้ func4 คืน 0 ได้คือ 0, 1, 3 (เลี้ยวซ้ายอย่างเดียว) เช่น `0 0` ก็ผ่าน

ผลทดสอบ: `So you got that one.  Try this one.`

---

## Phase 5 — แปลงตัวอักษรผ่านตาราง (bit masking)

### Assembly

```asm
40107a: call   string_length
40107f: cmp    $0x6,%eax              ; input ต้องยาว 6 ตัวอักษร
40108b: movzbl (%rbx,%rax),%ecx       ; c = input[i]
401096: and    $0xf,%edx              ; idx = c & 0xF  (4 บิตล่าง)
401099: movzbl 0x4024b0(%rdx),%edx    ; out[i] = array[idx]
4010a0: mov    %dl,0x10(%rsp,%rax)
4010a8: cmp    $0x6,%rax              ; ทำ 6 รอบ
4010b3: mov    $0x40245e,%esi
4010bd: call   strings_not_equal      ; out ต้องเท่ากับสตริงที่ 0x40245e
```

### แนวคิด

ตัวอักษรแต่ละตัวที่ป้อนถูกใช้เพียง **4 บิตล่าง** เป็นดัชนีในตาราง 16 ตัวที่ `0x4024b0` ผลลัพธ์ 6 ตัวต้องสะกดเป็นสตริงเป้าหมาย

### คำสั่ง GDB

```
(gdb) x/16cb 0x4024b0
0x4024b0 <array.3449>:   109 'm' 97 'a' 100 'd' 117 'u' 105 'i' 101 'e' 114 'r' 115 's'
0x4024b8 <array.3449+8>: 110 'n' 102 'f' 111 'o' 116 't' 118 'v' 98 'b' 121 'y' 108 'l'
(gdb) x/s 0x40245e
0x40245e:	"flyers"
```

ตาราง (ดัชนี → ตัวอักษร): `0:m 1:a 2:d 3:u 4:i 5:e 6:r 7:s 8:n 9:f 10:o 11:t 12:v 13:b 14:y 15:l`

| เป้าหมาย | ดัชนี | ตัวอักษรที่ (c & 0xF) = ดัชนี | ที่เลือก |
|---|---|---|---|
| f | 9 = 0x9 | `0x69` | **i** |
| l | 15 = 0xF | `0x6F` | **o** |
| y | 14 = 0xE | `0x6E` | **n** |
| e | 5 = 0x5 | `0x65` | **e** |
| r | 6 = 0x6 | `0x66` | **f** |
| s | 7 = 0x7 | `0x67` | **g** |

ตัวอักษรพิมพ์เล็ก `a`–`o` มีรหัส `0x61`–`0x6F` จึงเลือกตัวที่ 4 บิตล่างตรงกับดัชนีได้ง่าย

### คำตอบ

```
ionefg
```

คำตอบอื่นที่ให้ 4 บิตล่างเหมือนกันก็ผ่านเช่นกัน เช่น `IONEFG` (0x49, 0x4F, …) ซึ่งทดสอบแล้วว่าผ่าน

ผลทดสอบ: `Good work!  On to the next...`

---

## Phase 6 — เรียงลำดับ linked list

### Assembly (แบ่งเป็น 5 ช่วง)

**(1) ตรวจ input** ที่ `0x40110b`–`0x401151`: ลูปซ้อนสองชั้น

```asm
401117: mov (%r13),%eax ; sub $0x1,%eax ; cmp $0x5,%eax ; jbe ...  ; 1 <= a[i] <= 6
401135: ... cmp %eax,(%rbp) ; jne ...                               ; a[i] != a[j] สำหรับ j > i
```

ตัวเลข 6 ตัวต้องเป็นค่า 1–6 ที่ไม่ซ้ำกัน หรือก็คือ permutation ของ {1..6}

**(2) แปลง a[i] = 7 − a[i]** ที่ `0x401153`–`0x40116d`

```asm
401160: mov %ecx,%edx      ; ecx = 7
401162: sub (%rax),%edx    ; edx = 7 - a[i]
401164: mov %edx,(%rax)
```

**(3) เลือก node ตามดัชนี** ที่ `0x40116f`–`0x4011a9`: เริ่มจาก `0x6032d0` (node1) แล้วเดินตาม `->next` ไป `a[i]-1` ครั้ง จากนั้นเก็บ pointer ลงอาร์เรย์ `ptr[i]` ที่ `0x20(%rsp)`

**(4) ต่อ list ใหม่** ที่ `0x4011ab`–`0x4011d2`: `ptr[i]->next = ptr[i+1]` และ `ptr[5]->next = NULL`

**(5) ตรวจลำดับ** ที่ `0x4011da`–`0x4011f5`

```asm
4011df: mov 0x8(%rbx),%rax  ; rax = node->next
4011e3: mov (%rax),%eax     ; eax = next->value
4011e5: cmp %eax,(%rbx)     ; node->value >= next->value ?
4011e7: jge ...             ; ไม่ใช่ → ระเบิด
```

list ใหม่ต้อง**เรียงจากมากไปน้อย**

### คำสั่ง GDB

โครงสร้างของ node คือ `{ int value; int id; node *next; }` ขนาด 16 ไบต์

```
(gdb) x/12gx 0x6032d0
0x6032d0 <node1>:	0x000000010000014c	0x00000000006032e0
0x6032e0 <node2>:	0x00000002000000a8	0x00000000006032f0
0x6032f0 <node3>:	0x000000030000039c	0x0000000000603300
0x603300 <node4>:	0x00000004000002b3	0x0000000000603310
0x603310 <node5>:	0x00000005000001dd	0x0000000000603320
0x603320 <node6>:	0x00000006000001bb	0x0000000000000000
```

(คำสั่ง `x/3dw 0x6032d0` จะแสดงทีละฟิลด์เป็นเลขฐานสิบ ซึ่งอ่านง่ายกว่า)

word 8 ไบต์แรกของแต่ละ node เก็บ `id` ไว้ใน 4 ไบต์บน และ `value` ไว้ใน 4 ไบต์ล่าง (little-endian) ส่วน word ที่สองคือ `next`

| node | value (hex) | value |
|---|---|---|
| 1 | 0x14c | 332 |
| 2 | 0x0a8 | 168 |
| 3 | 0x39c | 924 |
| 4 | 0x2b3 | 691 |
| 5 | 0x1dd | 477 |
| 6 | 0x1bb | 443 |

### แนวคิด

เรียง value จากมากไปน้อยได้ node: **3 (924) → 4 (691) → 5 (477) → 6 (443) → 1 (332) → 2 (168)**

ลำดับนี้คือค่า **หลัง** แปลง `7 − a[i]` แล้ว จึงต้องย้อนกลับเพื่อหา input: 7−3=4, 7−4=3, 7−5=2, 7−6=1, 7−1=6, 7−2=5

ตรวจสอบได้ด้วย `break *0x4011da` แล้วใช้ `x/3dw $rbx` ไล่ดูตาม `next` ว่า value ลดลงตามลำดับ

### คำตอบ

```
4 3 2 1 6 5
```

ผลทดสอบ: `Congratulations! You've defused the bomb!`

---

## ปัญหาที่เจอระหว่างทำและวิธีแก้

| ปัญหา | วิธีตรวจ | สาเหตุและวิธีแก้ |
|---|---|---|
| `gdb ./bomb` เปิดไม่ได้ | ดูโครงสร้างโฟลเดอร์ใน Explorer | ไฟล์ `bomb` อยู่ในโฟลเดอร์ย่อย `bomb/` ต้อง `cd bomb` ก่อน |
| Phase 1 ระเบิดทั้งที่ข้อความถูก | `shell cat -A ans.txt` | คัดลอกผลของ `x/s` มาทั้งบรรทัด เลยมี `0x402400:` และ `"` ติดมาด้วย ต้องลบออก |
| Phase 1 ยังระเบิดหลังแก้ | `shell cat -A ans.txt` ไม่มี `$` ท้ายบรรทัด | ไม่มีการขึ้นบรรทัดใหม่ปิดท้าย `read_line` จึงตัด `.` ตัวสุดท้ายทิ้ง ต้องกด Enter ท้ายบรรทัด |
| Phase 2 ระเบิด | `bt` แสดงว่าระเบิดใน `read_six_numbers` ไม่ใช่ใน `phase_2` | ใส่ตัวเลขไม่ครบ 6 ตัว `sscanf` จึงคืนค่า < 6 แก้เป็น `1 2 4 8 16 32` |

`bt` (backtrace) ช่วยแยกได้ว่าระเบิดเพราะ **รูปแบบ input ผิด** (ระเบิดในฟังก์ชันอ่านข้อมูล) หรือ **ค่าผิด** (ระเบิดในตัว phase เอง)

---

## ผลการทดสอบรวม

```
$ ./bomb ans.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```

## สรุปเทคนิคที่ใช้

| ด่าน | แนวคิดของ Assembly | เครื่องมือหลัก |
|---|---|---|
| 1 | เทียบสตริงกับค่าคงที่ | `x/s` |
| 2 | ลูป + อาร์เรย์บน stack | `x/6dw $rsp` |
| 3 | `switch` ผ่าน jump table | `x/8gx` |
| 4 | recursion / binary search | `info registers`, `finish` |
| 5 | bit mask `& 0xF` + lookup table | `x/16cb`, `x/s` |
| 6 | linked list, การชี้ pointer, sorting | `x/12gx`, `x/3dw` |
