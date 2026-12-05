# Tinh tay 13 x 11, W = 4
 
Ban tham khao co ho tro AI; sinh vien can tu tinh va ve so do theo de bai.

| cnt | mplier | mplier[0] | mcand             | acc truoc         | acc sau           |
|-----|--------|-----------|-------------------|-------------------|-------------------|
| 0   | 1011   | 1         | 0000 1101         | 0000 0000         | 0000 1101         |
| 1   | 0101   | 1         | 0001 1010         | 0000 1101         | 0010 0111         |
| 2   | 0010   | 0         | 0011 0100         | 0010 0111         | 0010 0111         |
| 3   | 0001   | 1         | 0110 1000         | 0010 0111         | 1000 1111         |

Ket qua p = 143 (0x8f).

## Tra loi doi chieu

1. `mcand` phai rong 2W = 8 bit vi no dich trai mot bit sau moi chu ky. O cnt = 3, `mcand = 0110 1000` (104), khong the bieu dien bang 4 bit ma khong tran mat cac bit cao. Voi W = 16, can `mcand[31:0]`.

2. Voi W = 4, `cnt` dem 0..3, can 2 bit. Voi W = 16, `cnt` dem 0..15, can 4 bit. Tong quat `CW = max(1, ceil(log2(W)))`; trong RTL dung `(W > 1) ? $clog2(W) : 1`.

## So do datapath W = 16 de ve tren giay

- Thanh ghi: `acc[31:0]`, `mcand[31:0]`, `mplier[15:0]`, `cnt[3:0]`.
- Tin hieu `nap = (state == IDLE) && req_valid`; `tinh = (state == CALC)`.
- Khi `nap`: nap `acc = 0`, `mcand = zero_extend(a)`, `mplier = b`, `cnt = 0`.
- Khi `tinh`: neu `mplier[0]` thi `acc = acc + mcand`; dong thoi `mcand <<= 1`, `mplier >>= 1`, `cnt += 1`.
- Bo so sanh `cnt == 15` dua dieu kien ket thuc ve FSM; `acc[31:0]` noi thang ra `p`.
- Ngoai hai dieu kien `nap` va `tinh`, cac thanh ghi giu nguyen gia tri.

## Doi chieu dang song 3 x 0x8001, W = 16

- Canh len nhan yeu cau: 925 ns
- Canh len lam resp_valid len 1: 1085 ns
- So canh clock: 16
- Canh len nhan yeu cau ke tiep: 1105 ns
- acc khi cnt = 0, 1, 15: 0x00000000, 0x00000003, 0x00000003
- p khi resp_valid = 1: 0x00018003 (98307)
- Khop voi make trace tung chu ky: Co, 16/16.
- Khoang cach hai yeu cau: 180 ns = 18 chu ky.

So lieu doc tu VCD Verilator bang script co ho tro AI. GTKWave da nap VCD; can tu kiem tra truc quan va ve so do giay theo de bai.
