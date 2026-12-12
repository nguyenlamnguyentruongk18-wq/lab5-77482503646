# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS (206/206 phep nhan dung)
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI [t=205000]: p = 0 (0x00000000), mong doi = 143 (0x0000008f)
- Tren dang song: phep nhan dau tien (13 x 11 = 143), tai thoi diem t = 205 ns khi resp_valid = 1, tin hieu ngo ra p = 0 thay vi 143 do ngo vao b bi doi thanh ~b (0xfff4) sau khi bat tay req_valid && req_ready.
- Vi sao smoke test khong thay: smoke test giu nguyen gia tri a, b tren bus suot qua trinh nhan cho den khi xong phep tinh.
- Dong RTL sai va cach sua: dong `if (b[cnt]) acc <= acc + mcand;` trong `rtl/mul16.sv` doc truc tiep ngo vao `b` thay vi thanh ghi dich `mplier`. Sua thanh `if (mplier[0]) acc <= acc + mcand;`.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS (206/206)             |                                          |
| 2   | PASS (206/206)             |                                          |
| 3   | FAIL (93/206 sai)          |                                          |
| 4   | FAIL (204/206 sai)         |                                          |
| 5   | PASS (206/206)             |                                          |

- **Smoke test khong bao gio thu nhung tinh huong nao:** Smoke test luon gan cung `resp_ready = 1` (khong bao gio tao ap luc nguoc / backpressure) va chi gui yeu cau moi sau khi phep nhan truoc da hoan tat (`req_valid` khong bao gio bat khi mach dang ban).

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
