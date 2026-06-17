1. Prompt mới

Bạn là một lập trình viên Java thực hiện kiểm thử logic nghiệp vụ. Phân tích đoạn code dưới đây và kiểm tra xem có lỗi nghiệp vụ nào xảy ra khi biến `amount` bằng 0 hoặc là số âm hay không. Nếu phát hiện lỗi, hãy giải thích ngắn gọn nguyên nhân và sửa lại code Java để chỉ tính thuế VAT 10% khi `amount > 0`; các giá trị không hợp lệ cần được xử lý để tránh trả về kết quả sai.
Code cần phân tích:
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}

2. Đoạn code Java đã được AI sửa đổi

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than 0"
            );
        }

        return amount * 0.1;
    }

}

Giải thích ngắn gọn

Trong phiên bản ban đầu, nếu `amount` bằng 0 hoặc âm thì hàm vẫn tính VAT và trả về `0` hoặc một giá trị thuế âm, điều này không hợp lý về mặt nghiệp vụ. Phiên bản sửa đổi bổ sung kiểm tra đầu vào, chỉ cho phép tính thuế khi giá trị hóa đơn lớn hơn 0, đồng thời ném ra ngoại lệ khi dữ liệu không hợp lệ.
