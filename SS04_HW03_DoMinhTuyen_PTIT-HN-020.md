# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## Phân tích lý do Prompt thô dễ bỏ sót lỗi

Prompt:

```text
Mã này bị lỗi gì?
```

là một prompt quá ngắn và thiếu thông tin nên AI rất dễ bỏ sót lỗi logic.

Thứ nhất, đoạn mã không có lỗi cú pháp (Syntax Error), không phát sinh lỗi khi biên dịch (Compile Error) và cũng không xuất hiện Exception trong quá trình chạy. Vì vậy, nếu chỉ hỏi chung chung, AI có thể chỉ kiểm tra cú pháp và kết luận rằng chương trình "không có lỗi".

Thứ hai, prompt không cung cấp ngữ cảnh về mục đích của hàm là tìm phần tử trùng lặp đầu tiên, cũng không có ca kiểm thử cụ thể để AI đối chiếu giữa kết quả mong đợi và kết quả thực tế.

Thứ ba, đây là lỗi logic (Logic Error). Trong vòng lặp bên trong, biến `j` được khởi tạo bằng `i`, khiến lần so sánh đầu tiên luôn là:

```java
arr[i] == arr[i]
```

Biểu thức này luôn đúng nên hàm luôn trả về phần tử đầu tiên của mảng, kể cả khi mảng hoàn toàn không có phần tử trùng lặp.

Ví dụ với mảng:

```java
{1, 2, 3, 4}
```

Kết quả đúng phải là:

```text
null
```

Tuy nhiên chương trình lại trả về:

```text
1
```

Điều này chứng tỏ thuật toán có lỗi logic mặc dù vẫn biên dịch và chạy bình thường.

---

# Prompt tối ưu

## Prompt

```text
Bạn là một Code Auditor có nhiều kinh nghiệm trong việc phân tích thuật toán Java, phát hiện lỗi logic và tối ưu hiệu năng.

Tôi có đoạn mã Java sau:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}

Hãy phân tích đoạn mã với ca kiểm thử sau:

int[] arr = {1, 2, 3, 4};

Kết quả mong đợi là null vì mảng không có phần tử trùng lặp, nhưng chương trình lại trả về 1.

Yêu cầu:

1. Đóng vai trò là Code Auditor.
2. Xác định chính xác nguyên nhân gây ra lỗi logic.
3. Giải thích vì sao thuật toán cho kết quả sai.
4. Đánh giá độ phức tạp của thuật toán hiện tại.
5. Sửa lại thuật toán bằng HashSet để giảm độ phức tạp từ O(N²) xuống O(N).
6. Giữ nguyên chữ ký của phương thức.
7. Trả về mã nguồn Java hoàn chỉnh và giải thích ngắn gọn các thay đổi.
```

---

# Phản hồi của AI

## Giải thích

Nguyên nhân của lỗi là vòng lặp bên trong được khởi tạo bằng:

```java
int j = i;
```

Ngay lần lặp đầu tiên sẽ xảy ra phép so sánh:

```java
arr[i] == arr[i]
```

Biểu thức này luôn đúng vì một phần tử luôn bằng chính nó, do đó hàm luôn trả về phần tử đầu tiên của mảng.

Ngoài ra, thuật toán sử dụng hai vòng lặp lồng nhau nên có độ phức tạp thời gian là **O(N²)**.

Một cách tối ưu hơn là sử dụng `HashSet`. Khi duyệt từng phần tử, nếu phần tử đã tồn tại trong `HashSet` thì đó chính là phần tử trùng lặp đầu tiên. Cách này chỉ cần duyệt mảng một lần nên có độ phức tạp **O(N)**.

---

# Mã nguồn Java sau khi sửa

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        Set<Integer> visited = new HashSet<>();

        for (int num : arr) {
            if (visited.contains(num)) {
                return num;
            }
            visited.add(num);
        }

        return null;
    }
}
```
