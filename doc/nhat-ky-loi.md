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
| 1   | PASS (206/206)             | FAIL (LOI A1, scoreboard)                |
| 2   | PASS (206/206)             | FAIL (LOI A2)                            |
| 3   | FAIL (93/206 sai)          | FAIL (LOI A3, scoreboard)                |
| 4   | FAIL (204/206 sai)         | FAIL (scoreboard)                        |
| 5   | PASS (206/206)             | FAIL (LOI A1, scoreboard)                |

- **Smoke test khong bao gio thu nhung tinh huong nao:** Smoke test luon gan cung `resp_ready = 1` (khong bao gio tao ap luc nguoc / backpressure) va chi gui yeu cau moi sau khi phep nhan truoc da hoan tat (`req_valid` khong bao gio bat khi mach dang ban).

## Ban 1

- Dong LOI dau tien: `LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)`
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 (va scoreboard)
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t = 1465 ns mach vao DONE (`resp_valid = 1`) nhung `resp_ready = 0`; den canh ke tiep t = 1475 ns `resp_valid` tu tut ve `0` du chua bat tay xong.
- Gia thuyet (dong RTL nao sai, vi sao): Trong FSM, nhanh chuyen trang thai tu `DONE` sang `IDLE` khong kiem tra dieu kien `if (resp_ready)` ma nhay thang ve `IDLE` sau 1 chu ky.
- Xac nhan: Trong `rtl_loi/mul16_l1.sv`, dong `DONE: if (resp_ready) state_next = IDLE;` bi viet thanh `DONE: state_next = IDLE;`.

## Ban 2

- Dong LOI dau tien: `LOI A2 t=205000: req_ready va resp_valid cung bang 1`
- Kiem tra nao bat duoc: A2
- Tren dang song: Tai t = 205 ns khi phep nhan dau tien xong (`state == DONE`), `resp_valid = 1` nhung dong thoi `req_ready` cung bang `1`.
- Gia thuyet: Logic gan `req_ready` khong chi kiem tra `state == IDLE` ma cho phep bang `1` ca khi `state == DONE` (tuc `state != CALC`).
- Xac nhan: Trong `rtl_loi/mul16_l2.sv`, dong `assign req_ready = (state == IDLE);` bi sua thanh `assign req_ready = (state != CALC);`.

## Ban 3

- Dong LOI dau tien: `LOI A3 t=195000: do tre 15 chu ky, dac ta la 16`
- Kiem tra nao bat duoc: A3 (va scoreboard)
- Tren dang song: Yeu cau dau tien duoc nhan tai t = 45 ns, nhung den t = 195 ns (sau 15 chu ky) `resp_valid` da len `1` thay vi 16 chu ky, dan den thieu 1 vong dich-cong.
- Gia thuyet: Dieu kien ket thuc vong tinh `CALC` dung nguong dem `W - 2` thay vi `W - 1`.
- Xac nhan: Trong `rtl_loi/mul16_l3.sv`, tham so `localparam int LAST = W - 1;` bi doi thanh `localparam int LAST = W - 2;`.

## Ban 4

- Dong LOI dau tien: `LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000`
- Kiem tra nao bat duoc: scoreboard
- Tren dang song: Phep nhan thu 2 (`0 x 0`) tai t = 385 ns tra ra `p = 0x0000008f` (ket qua cua phep nhan thu 1 `13 x 11`), thanh ghi `acc` khong duoc xoa ve `0` khi bat dau phep moi.
- Gia thuyet: Nhanh nap du lieu dau vao o trang thai `IDLE && req_valid` trong datapath thieu lenh `acc <= '0;`.
- Xac nhan: Trong `rtl_loi/mul16_l4.sv`, lenh `acc <= '0;` trong khoi `if (state == IDLE && req_valid)` da bi xoa.

## Ban 5

- Dong LOI dau tien: `LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)`
- Kiem tra nao bat duoc: A1 (va scoreboard)
- Tren dang song: Tai t = 3835 ns mach dang o `DONE` (`resp_valid = 1`, `p = 0x599f047b`) va bi giu do `resp_ready = 0`, nhung driver bat `req_valid = 1` cho yeu cau ke tiep lam `acc` bi nap lai ve `0` tai t = 3845 ns trong khi van dang o `DONE`.
- Gia thuyet: Dieu kien nap thanh ghi datapath kiem tra `state != CALC && req_valid` thay vi `state == IDLE && req_valid`, nen khi dang o `DONE` ma `req_valid = 1` thi `acc` bi xoa mat.
- Xac nhan: Trong `rtl_loi/mul16_l5.sv`, dong `if (state == IDLE && req_valid) begin` bi sua thanh `if (state != CALC && req_valid) begin`.

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
