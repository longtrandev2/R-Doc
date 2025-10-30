
#  BUỔI 1 – Làm quen R và dữ liệu

## Mục tiêu

* Biết cách chạy lệnh trong RStudio.
* Hiểu qua về các kiểu dữ liệu cơ bản trong R, đặc biệt là dataframe



## I. Giới thiệu cơ bản

### R là gì
R là ngôn ngữ lập trình phổ biến được sử dụng để **tính toán thống kê** và **trình bày đồ họa**.

Công dụng phổ biến nhất của nó là **phân tích** và **trực quan hóa dữ liệu.**

### Tại sao nên sử dụng R?
Đây là một nguồn tài nguyên tuyệt vời để phân tích dữ liệu, trực quan hóa dữ liệu, khoa học dữ liệu và học máy
Nó cung cấp nhiều kỹ thuật thống kê (như kiểm tra thống kê, phân loại, phân cụm và giảm dữ liệu)
Thật dễ dàng để vẽ đồ thị trong R, như biểu đồ hình tròn, biểu đồ, ô hộp, ô phân tán, v.v.
Nó hoạt động trên các nền tảng khác nhau (Windows, Mac, Linux)
Nó là mã nguồn mở và miễn phí
Nó có sự hỗ trợ cộng đồng lớn
Nó có nhiều gói (thư viện hàm) có thể được sử dụng để giải quyết các vấn đề khác nhau

## II. Một số câu lệnh và kiểu dữ liệu 
### 1. Lệnh in và comment trong R
### a) Cách in output 
Trong R có 2 cách in output ra màn hình console 
**Cách 1**: Muốn in gì thì viết thẳng ra
```r
# Dòng này sẽ in ra Hello World
"Hello World"
# Dòng này sẽ in ra 10
5 + 5
```
Cách 2: Dùng lệnh print
Ví dụ
```r
print("Hello World") # Output: Hello World
print(5 + 5) # Output : 10
```
### b) Comment
Comment chỉ đơn giản là việc chú thích, note lại cho dễ hiểu
Cú pháp: **#** `comment`
```r
# Đây là comment
```
### 2. Biến và một số kiểu dữ liệu trong R  
### a) Biến
Biến đơn giản là thứ để lưu trữ giá trị dữ liệu

Cú pháp :`tenbien <- giá trị`
Ví dụ:
```r
name <- "John"
age <- 40

name   # output "John"
age    # output 40
```
**Quy tắc đặt tên biến**:
- Một biến **có thể** có tên ngắn (như x và y) hoặc tên mang tính mô tả hơn (age, carname, Total_volume). Quy tắc cho biến R là:
- Tên biến phải bắt đầu bằng một chữ cái và có thể là sự kết hợp của các chữ cái, chữ số, dấu chấm (.) và gạch dưới (_). Nếu nó bắt đầu bằng dấu chấm (.), thì không thể có chữ số theo sau.
- Tên biến **không thể** bắt đầu bằng số hoặc dấu gạch dưới (_)
- Tên biến có phân biệt chữ hoa chữ thường (tuổi, Tuổi và AGE là ba biến khác nhau)
- Các từ dành riêng **không thể** được sử dụng làm biến (TRUE, FALSE, NULL, if...)
Ví dụ: 
```r
# Legal variable names:
myvar <- "John"
my_var <- "John"
myVar <- "John"
MYVAR <- "John"
myvar2 <- "John"
.myvar <- "John"

# Illegal variable names:
2myvar <- "John"
my-var <- "John"
my var <- "John"
_my_var <- "John"
my_v@ar <- "John"
TRUE <- "John"
```
### b) Kiểu dữ liệu trong R
Các kiểu dữ liệu cơ bản trong R có thể được chia thành các loại sau:

- `numeric`  - (10,5, 55, 787)
- `integer`  - (1L, 55L, 100L, trong đó chữ "L" khai báo đây là số nguyên)
- `complex`  - (9 + 3i, trong đó "i" là phần ảo)
- `character`  (còn gọi là chuỗi) - ("k", "R thú vị", "FALSE", "11.5")
- `logical`  (còn gọi là boolean) - (TRUE hoặc FALSE)
Chúng ta có thể sử dụng hàm class() để kiểm tra kiểu dữ liệu của biến:
Ví dụ
```r
# numeric
x <- 10.5
class(x)

# integer
x <- 1000L
class(x)

# complex
x <- 9i + 3
class(x)

# character/string
x <- "R is exciting"
class(x)

# logical/boolean
x <- TRUE
class(x)
```
### c) Các dữ liệu có cấu trúc(Đây là phần quan trọng để làm việc với data)
Cấu trúc dữ liệu được sử dụng để lưu trữ và sắp xếp các giá trị.
R cung cấp nhiều cấu trúc dữ liệu tích hợp. Mỗi cái được sử dụng để xử lý dữ liệu theo những cách khác nhau:
- **Vector**
- **Lists**
- **Matrices**
- **Array**
- **Data Frames**

#### 1. Vector
Hiểu đơn giản vector lưu trữ các giá trị, dữ liệu có cùng kiểu
**Cú pháp**:
`Tên vector` <- `c(dữ liệu)`
Dữ liệu ở đây là các giá trị có cùng kiểu, nếu có nhiều thì phân cách bằng dấu `,`
Ví dụ
```r
# Vector này lưu trữ các chuỗi là tên các loại quả
fruits <- c("banana", "apple", "orange")

# Vector này lưu trữ các số
nums <- c(1, 2, 3, 4 ,5)

# Cách tạo vector có nhiều giá trị số cách đều nhau
nums <- c(1:5) # có 5 giá trị từ 1 đến 5 như ở trên
```
**Cách lấy ra độ dài của vector**
Ta sẽ dùng hàm `length(tên vector)`
Ví dụ
```r
fruits <- c("banana", "apple", "orange")

length(fruits) #-> sẽ ra 3
```
**Cách sắp xếp vector**
Sử dụng hàm `sort(tên vector)`
Ví dụ:
```r
fruits <- c("banana", "apple", "orange", "mango", "lemon")
numbers <- c(13, 3, 5, 7, 20, 2)

sort(fruits)  # Sort theo thứ tự từ điển
sort(numbers) # Sort theo giá trị
# sort mặc định là tăng dần
sort(numbers, decreasing = FALSE) # tăng dần
sort(numbers, decreasing = TRUE) # giảm dần
```
**Cách truy cập vào các phần tử của vector**
Cú pháp `namevector[index]`
Ví dụ:
```r
fruits <- c("banana", "apple", "orange")
# Truy cập vào phân tử đầu tiên (banana)
fruits[1] 
# Truy cập nhiều phần tử
fruits[c(1, 3)] # banana orange
# ngăn cách nhau bằng dấu ,
```
**Thay đổi phần tử trong vector**
Đơn giản là gán lại giá trị cho nó mà thôi
```r
fruits <- c("banana", "apple", "orange", "mango", "lemon")

# Change "banana" to "pear"
fruits[1] <- "pear"

# Print fruits
fruits
```
#### 2. List
Đây là cấu trúc giống vector nhưng nó có thể lưu được nhiều kiểu dữ liệu chứ không chỉ 1 kiểu
```r
# List of strings
thislist <- list("apple", "banana", "cherry")

# Print the list
thislist
```
Tìm hiểu thêm ở đây https://www.w3schools.com/r/r_lists.asp

#### 3. Matrice
Tự tìm hiểu https://www.w3schools.com/r/r_matrices.asp
#### 4. Arrays
https://www.w3schools.com/r/r_arrays.asp
#### 5. Data Frames(Phần rất quan trọng)
**Data Frames** là dữ liệu được hiển thị ở định dạng dưới dạng bảng.
**Data Frames** có thể có nhiều loại dữ liệu khác nhau bên trong nó. Trong khi cột đầu tiên có thể là ký tự thì cột thứ hai và thứ ba có thể là số hoặc logic. Tuy nhiên, mỗi cột **phải có cùng loại dữ liệu**.
**Sử dụng** hàm `data.frame()` để tạo Data Frames:
Ví dụ
```r
# Create a data frame
salaryTable <- data.frame (
  id = c("B101", "B202", "B303"),
  name = c("James", "John", "David"),
  salary = c(60, 30, 45)
)

# Như ở trên ta sẽ tạo ra các cột là các vector có n chiều và dữ liệu của chúng, mỗi giá trị là 1 hàng

# Cách khác là khai báo cột ở ngoài
id = c("B101", "B202", "B303")
name = c("James", "John", "David")
salary = c(60, 30, 45)

salaryTable <- data.frame (
  id, name, salary
)
# Print the data frame
salaryTable
```
**Lưu ý quan trọng**: độ dài của các vector phải là bằng nhau, ví dụ ở trên là 3 (3 hàng)

#### Summarize the Data
Sử dụng hàm `summary()`
```r
id = c("B101", "B202", "B303")
name = c("James", "John", "David")
salary = c(60, 30, 45)

salaryTable <- data.frame (
  id, name, salary
)
# Print the data frame
salaryTable

summary(Data_Frame)
```
### Cách truy cập vào các phần tử trong bảng

Giả sử ta có bảng:

```r
Bang3 <- data.frame(
  Order.Number = c("ORD001", "ORD002", "ORD003"),
  Warehouse.ID = c("AXW291", "GUT930", "NXH382"),
  Order.Quantity = c(10, 20, 15)
)
```

#### Truy cập bằng `$`

Cách dễ và phổ biến nhất:

```r
Bang3$Order.Quantity
```

Trả về toàn bộ cột “Order.Quantity”.

Bạn cũng có thể thao tác với cột này như vector:

```r
mean(Bang3$Order.Quantity)   # Tính trung bình
sum(Bang3$Order.Quantity)    # Tính tổng
```

---

#### Truy cập bằng chỉ số (index)

R đếm từ **1**, không phải từ 0 như C/C++.

```r
Bang3[, 3]        # Cột thứ 3
Bang3[, "Order.Quantity"]   # Cột tên là Order.Quantity
```

> ⚠️ Dấu phẩy “,” là bắt buộc — nó phân biệt hàng và cột.
> `Bang3[,3]` nghĩa là “lấy tất cả hàng, chỉ cột thứ 3”.

---

##### Truy cập **hàng (row)** trong `data.frame`

#### Theo số thứ tự hàng

```r
Bang3[1, ]   # Lấy hàng đầu tiên
Bang3[2, ]   # Lấy hàng thứ 2
```

#### Theo điều kiện (lọc hàng)

Cách hay dùng nhất trong phân tích dữ liệu:

```r
subset(Bang3, Warehouse.ID == "GUT930")
```

hoặc:

```r
Bang3[Bang3$Warehouse.ID == "GUT930", ]
```

Cả hai đều lọc ra các dòng có `Warehouse.ID` là “GUT930”.

---

#### Kết hợp truy cập hàng + cột

| Mục tiêu                           | Cách làm                                       |
| ---------------------------------- | ---------------------------------------------- |
| Lấy hàng 2, cột 3                  | `Bang3[2, 3]`                                  |
| Lấy hàng 1–2, cột “Order.Quantity” | `Bang3[1:2, "Order.Quantity"]`                 |
| Lấy nhiều cột cụ thể               | `Bang3[, c("Warehouse.ID", "Order.Quantity")]` |
| Lấy 1 phần bảng (sub-frame)        | `Bang3[1:2, 2:3]`                              |
### Thêm hàng, cột mới 
#### Thêm hàng
Sử dụng `rbind()` để thêm hàng mới
Ví dụ
```r
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

# Add a new row
Data_Frame <- rbind(Data_Frame, c("Strength", 110, 110))
# 1 hàng mới được thêm
Data_Frame
```
**Lưu ý:** Hàng mới kiểu dữ liệu và thứ tự cần khớp với bảng
#### Thêm cột
Sử dụng `cbind()` để thêm cột mới
```r
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

# Add a new column
Data_Frame <- cbind(Data_Frame, Steps = c(1000, 6000, 2000))
# Một cột tên là step với 3 hàng được thêm
Data_Frame
```
**Lưu ý**: Cột mới là vector có số chiều phải bằng các cột trong bảng
### Remove Rows and Columns
Sử dụng hàm `c()`

Ví dụ
```r
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

# Xóa hàng 2 cột 1
Data_Frame <- Data_Frame[-c(2), -c(1)]
# Tham số đầu tiên là hàng, tham số thứ 2 là cột
# Có thể bỏ trống một trong hay nếu không muốn xóa
Data_Frame
```

### Amount of Rows and Columns
Sử dụng hàm `dim()` để tìm số lượng hàng và cột trong Data Frame:

Ví dụ
```r
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

dim(Data_Frame)
```
Ngoài ra có thể sử dụng hàm `ncol()` để tìm số cột và `nrow()` để tìm số hàng:
Ví dụ
```r
Data_Frame <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

ncol(Data_Frame) # Sẽ ra 3
nrow(Data_Frame) # Sẽ ra 3
```

### Kết hợp nhiều Data Frames
Sử dụng hàm `rbind()` để kết hợp hai hoặc nhiều Data Frame trong R theo chiều dọc:

```r
Data_Frame1 <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

Data_Frame2 <- data.frame (
  Training = c("Stamina", "Stamina", "Strength"),
  Pulse = c(140, 150, 160),
  Duration = c(30, 30, 20)
)

New_Data_Frame <- rbind(Data_Frame1, Data_Frame2)
New_Data_Frame
```
Sử dụng hàm `cbind()` để kết hợp hai hoặc nhiều Data Frame trong R theo chiều ngang:
```r
Data_Frame3 <- data.frame (
  Training = c("Strength", "Stamina", "Other"),
  Pulse = c(100, 150, 120),
  Duration = c(60, 30, 45)
)

Data_Frame4 <- data.frame (
  Steps = c(3000, 6000, 2000),
  Calories = c(300, 400, 300)
)

New_Data_Frame1 <- cbind(Data_Frame3, Data_Frame4)
New_Data_Frame1
```