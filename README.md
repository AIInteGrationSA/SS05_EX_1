# SS05 - EX1: Phan tich va lua chon Metadata Description toi uu

## Phuong an lua chon

Phuong an toi uu la **Phuong an B - Mo ta chi tiet va tuong minh**.

## Phan tich phuong an chon

Trong Spring AI Function Calling, LLM khong doc code Java nhu lap trinh vien. Model nhin thay ten tool, mo ta tool va schema tham so duoc sinh ra tu method/function signature. Vi vay metadata description la phan "hop dong ngu nghia" giup model quyet dinh:

- Khi nao can goi tool nao.
- Tool do lam viec gi.
- Can trich xuat tham so nao tu cau hoi nguoi dung.
- Thu tu suy luan nghiep vu, vi du kiem tra phong truoc roi moi tinh tien.

Phuong an B tot nhat vi mo ta ro ranh gioi giua hai tool:

### `getRoomAvailability`

Mo ta nay noi ro tool dung de **kiem tra tinh trang con phong** dua tren:

- `checkInDate`, dinh dang `yyyy-MM-dd`.
- `checkOutDate`, dinh dang `yyyy-MM-dd`.
- `roomType`, vi du `Deluxe`, `Standard`.

No cung noi ro ket qua tra ve gom trang thai va don gia moi dem. Dieu nay rat quan trong vi tool tinh gia can biet loai phong va so ngay luu tru, con don gia co the den tu ket qua kiem tra phong.

### `calculateTotalPrice`

Mo ta nay noi ro tool dung de **tinh tong chi phi luu tru**, khong phai kiem tra phong. No dat dieu kien nghiep vu:

- Chi goi sau khi da xac dinh duoc `roomType`.
- Can `numberOfDays` thuc te.
- `numberOfDays` phai lon hon 0.

Phan "chi duoc goi sau khi..." giup model lap ke hoach dung: neu nguoi dung hoi "tu ngay mai trong 3 ngay, phong Deluxe bao nhieu tien", AI nen goi `getRoomAvailability` truoc de xac nhan phong va don gia, sau do moi goi `calculateTotalPrice`.

## Phan tich cac phuong an loai tru

## Phuong an A - Mo ta toi gian

Rui ro lon nhat cua phuong an A la thieu ngu canh va thieu schema ngu nghia.

`@Description("Check phong trong khach san")` qua ngan. Model khong duoc huong dan phai trich xuat ngay nhan phong, ngay tra phong va loai phong. Voi cau hoi "toi muon phong Deluxe tu ngay mai trong 3 ngay", LLM co the goi tool nhung truyen thieu `checkOutDate`, hoac truyen chuoi "ngay mai" thay vi ngay ISO.

`@Tool(description = "Tinh toan gia tien phong")` cung mo ho. Model khong biet tool tinh tong tien theo so ngay, tinh don gia, hay tinh gia phong theo ngay bat ky. Neu hai tool cung lien quan den "phong" va "gia", mo ta ngan lam tang kha nang goi sai tool.

Trong Function Calling, mo ta ngan co the van chay o demo don gian, nhung rat yeu khi hoi thoai that co ngay tuong doi, loai phong, so dem, coupon, hoac yeu cau xac nhan tinh trang phong truoc khi dat.

## Phuong an C - Mo ta ky thuat noi bo

Phuong an C sai trong goc nhin agent design vi no mo ta cach cai dat thay vi muc dich nghiep vu.

Vi du:

- "ket noi toi bang room_status trong MySQL DB qua JPA"
- "goi ham calculateTotalPrice nhan vao String roomType va int numberOfDays"
- "tra ve double dai dien cho tich cua don gia phong nhan voi so ngay"

Nhung thong tin nay khong giup LLM hieu khi nao nen goi tool. Model khong can biet MySQL, JPA hay ten class noi bo. Cang dua nhieu chi tiet ha tang vao prompt, prompt cang nhieu nhieu va de lam model tap trung sai cho.

Rui ro cu the:

- Lo ro chi tiet noi bo he thong, khong can thiet cho nguoi dung.
- Model co the lap lai cac chi tiet ky thuat trong cau tra loi.
- Khong huong dan dinh dang ngay `yyyy-MM-dd`.
- Khong neu dieu kien nghiep vu "kiem tra phong truoc, tinh tien sau".
- Mo ta `calculateTotalPrice` nhan `String` va `int` chi la kieu Java, khong phai y nghia tham so.

## Ket luan

Metadata Description tot phai viet theo ngon ngu nghiep vu, ro muc dich, ro tham so, ro dinh dang va ro dieu kien su dung. Phuong an B dap ung tot nhat cac tieu chi nay, nen giam kha nang model goi nham tool hoac truyen thieu tham so.
"# SS05_EX_1" 
