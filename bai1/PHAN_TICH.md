# phan tich va thiet ke: lich suat chieu cgv

## 1. input va output cua tung chuc nang

| Chuc nang | Input | Output khi hop le | Truong hop loi va ket qua |
|---|---|---|---|
| 1. xem lich | tieu chi 1, 2 hoac 3 | danh sach suat da sap xep theo tieu chi | tieu chi sai: `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`; lich goc khong thay doi |
| 2. dat ve | ma suat va so ve | `Đã đặt vé suất <mã>, còn <n> ghế` | ma khong ton tai: `Lỗi: Không có suất <mã>`; het ve: `Lỗi: Suất <mã> đã hết vé`; so ve khong hop le: `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. xem suat con ve | khong can input them | cac suat co ghe trong lon hon 0, theo gio tang va phong tang | neu khong con suat nao thi danh sach rong |
| 4. thoat | lua chon 4 | in `Tạm biệt!` va ket thuc chuong trinh | khong co |

cac truong hop can chu y:

- ma suat khong phan biet chu hoa, chu thuong va bo khoang trang dau cuoi. vi du ` s02 ` tim duoc `S02`.
- so ve phai la so nguyen lon hon 0 va khong vuot qua so ghe hien co. chuoi rong, so am, 0, so thap phan hoac so lon hon suc chua deu bi tu choi.
- neu suat da co 0 ghe thi bao het ve truoc khi kiem tra so ve.
- dat thanh cong thi cap nhat truc tiep so ghe trong cua suat do.
- xem lich chi tao list moi, khong doi thu tu list goc.

## 2. luong chuong trinh

ma gia:

```text
tao danh sach suat chieu
lap menu chinh:
    nhap lua chon
    neu lua chon = 1:
        hien menu tieu chi
        nhap tieu chi
        kiem tra tieu chi
        sap xep va in danh sach
        neu loi thi in "Lỗi: ..." va quay lai menu chinh
    neu lua chon = 2:
        nhap ma suat va so ve
        tim suat, kiem tra so ghe, cap nhat so ghe
        neu loi thi in "Lỗi: ..." va quay lai menu chinh
    neu lua chon = 3:
        loc suat con ghe va in theo gio
    neu lua chon = 4:
        in loi chao va ket thuc
    truong hop khac:
        in thong bao lua chon khong hop le
```

cac ham nghiep vu trong `suat_chieu.py` chi xu ly du lieu, khong goi `input()` hoac `print()`. phan nhap va hien thi nam trong `main.py`.

## 3. khoa tuple cua ba tieu chi va chay tay tieu chi 2

python so sanh tuple tu trai sang phai. no so sanh phan tu dau tien; neu bang nhau thi so sanh phan tu tiep theo, tiep tuc cho den khi tim thay cap khac nhau.

- tieu chi 1: `(gio, phong)`. gio tang dan; neu cung gio thi phong tang dan.
- tieu chi 2: `(-ghe_trong, gio, phong)`. doi dau so ghe de so ghe nhieu hon co khoa nho hon; neu cung ghe thi gio tang dan, roi phong tang dan.
- tieu chi 3: `(ten_phim, gio)`. ten phim theo thu tu chu cai tang dan; neu cung phim thi gio tang dan.

chay tay tieu chi 2:

| Ma | Ghe trong | Khoa tuple |
|---|---:|---|
| S01 | 42 | `(-42, "19:30", 3)` |
| S02 | 120 | `(-120, "09:15", 1)` |
| S03 | 42 | `(-42, "09:15", 2)` |
| S04 | 0 | `(0, "21:50", 1)` |
| S05 | 80 | `(-80, "14:00", 2)` |
| S06 | 42 | `(-42, "19:30", 1)` |

sap xep khoa tuple tang dan:

1. S02: `(-120, "09:15", 1)`
2. S05: `(-80, "14:00", 2)`
3. S03: `(-42, "09:15", 2)`
4. S06: `(-42, "19:30", 1)`
5. S01: `(-42, "19:30", 3)`
6. S04: `(0, "21:50", 1)`

ket qua ma suat: `S02, S05, S03, S06, S01, S04`.

## 4. vi sao khoa (ghe trong, gio, phong) voi reverse=True sai

`reverse=True` dao chieu so sanh cua ca tuple, khong chi rieng so ghe. voi khoa `(ghe_trong, gio, phong)`, nhom cung 42 ghe se bi xep gio giam dan va phong giam dan.

ket qua sai cu the cua nhom 42 ghe la:

- S01: 19:30, phong 3
- S06: 19:30, phong 1
- S03: 09:15, phong 2

trong khi ket qua dung phai la S03, S06, S01: gio tang dan, roi phong tang dan. vi vay can dung khoa `(-ghe_trong, gio, phong)` va khong can tham so `reverse`.

## 5. big-o, sorted va list.sort()

`sort_shows` goi `sorted` mot lan voi mot khoa tuple. voi n suat:

- thoi gian: `O(n log n)` trong truong hop tong quat.
- bo nho phu: `O(n)` de tao danh sach ket qua moi.

`sorted(shows, key=...)` tra ve mot list moi va giu nguyen list `shows` ban dau. nguoc lai, `shows.sort(key=...)` sap xep truc tiep list hien tai va tra ve `None`, nen khong phu hop voi yeu cau giu lich goc.

voi 20.000 suat, moi tieu chi chi can mot lan `sorted`; khoa tuple xu ly ca tieu chi chinh va phu trong cung mot lan sap xep.
