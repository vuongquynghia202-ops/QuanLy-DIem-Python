# QuanLy-DIem-Python
QuanLyDiem_Python
Ung dung dong lenh viet bang Python giup doc danh sach diem cua sinh vien tu tep CSV, tinh diem trung binh, xep loai hoc luc, tim sinh vien co diem cao nhat va xuat bao cao thong ke.
Yeu cau moi truong
He dieu hanh: Linux / Ubuntu (hoac WSL2)
Ngon ngu: Python 3.x
Cau truc thu muc du an
QuanLyDiem_Python/
├── data/
│   └── sinhvien.csv
├── src/
│   └── main.py
├── tests/
│   └── test_main.py
├── result/
│   └── baocao.txt
├── README.md
├── LICENSE
└── .gitignore
Huong dan chay chuong trinh va kiem thu
Di chuyen vao thu muc goc cua du an:
cd QuanLyDiem_Python
Chay chuong trinh chinh:
python3 src/main.py
Chay kiem thu don vi:
python3 -m unittest discover -s tests
Dinh dang du lieu dau vao va vi du ket qua
Dau vao (data/sinhvien.csv): ma_sv,ho_ten,diem_python,diem_cSDL (thang diem 0 - 10).
Ket qua xuat ra (result/baocao.txt):
Tong so sinh vien: 5
Diem trung binh cao nhat: 9.25
Sinh vien dat ket qua cao nhat: Le Chi (SV03)
Thong tin tac gia
Ho va ten: Vuong Quy Nghia
Ma sinh vien: 2400159
Lop: CNTTK4818
Ghi chu cap nhat
Da kiem thu day du chuc nang tinh diem trung binh, xep loai va xuat bao cao thong ke.
