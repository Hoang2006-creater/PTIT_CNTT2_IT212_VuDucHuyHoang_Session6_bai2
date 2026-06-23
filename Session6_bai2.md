1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính

Trong các hệ thống thương mại điện tử như SpeedyCart, thứ tự thực hiện các phép tính khuyến mãi, chiết khấu, thuế và phí vận chuyển có ảnh hưởng trực tiếp đến:

Tính chính xác của hóa đơn.
Tính hợp pháp về thuế (VAT phải tính trên giá trị sau chiết khấu theo quy định nghiệp vụ).
Tránh thất thoát doanh thu.
Tránh khiếu nại từ khách hàng.
Đảm bảo tính nhất quán giữa hệ thống bán hàng, kế toán và báo cáo tài chính.

Ví dụ:

Nếu tính VAT trước khi áp dụng coupon ⇒ khách hàng bị tính thuế cao hơn thực tế.
Nếu miễn phí vận chuyển dựa trên tổng tiền đã gồm VAT ⇒ có thể miễn phí sai đối tượng.
Nếu áp dụng Loyalty Discount trước Coupon ⇒ kết quả cuối cùng khác hoàn toàn.

Vì vậy cần áp dụng kỹ thuật Chain-of-Thought (CoT) để buộc AI suy luận từng bước theo đúng trình tự nghiệp vụ thay vì nhảy thẳng tới kết quả.

2. Prompt CoT được thiết kế

Bạn là một Senior Software Architect và Financial System Analyst có kinh nghiệm xây dựng hệ thống thanh toán thương mại điện tử.

Nhiệm vụ của bạn là phân tích quy trình tính tiền đơn hàng theo phương pháp Chain-of-Thought (CoT).

QUAN TRỌNG:

Phải suy luận từng bước.
Không được bỏ qua bất kỳ bước tính toán nào.
Luôn giải thích lý do của từng bước.
Xác định rõ thứ tự ưu tiên xử lý.
Chỉ sinh mã Java sau khi hoàn tất phân tích.

QUY TẮC NGHIỆP VỤ

Bước 1:
Tính tổng tiền gốc của giỏ hàng.

Bước 2:
Áp dụng Product Discount.

Bước 3:
Áp dụng Coupon Code.

Điều kiện:

Giảm 10% tổng đơn hàng.
Tối đa 100,000 VND.
Chỉ áp dụng nếu giá trị đơn hàng sau Product Discount ≥ 500,000 VND.

Bước 4:
Áp dụng Loyalty Discount.

Gold giảm 5%.
Platinum giảm 10%.

Tính trên số tiền sau khi đã trừ Coupon.

Bước 5:
Xác định phí vận chuyển.

Dưới hoặc bằng 10km = 30,000 VND.
Mỗi km vượt quá 10km cộng thêm 5,000 VND.
Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước VAT > 1,000,000 VND.

Bước 6:
Tính VAT.

VAT = 10%

Tính trên:

(Tổng tiền sau chiết khấu + phí vận chuyển)

Bước 7:
Tính tổng tiền cuối cùng.

YÊU CẦU 1

Liệt kê thứ tự xử lý đúng.

Giải thích tại sao từng bước phải đứng ở vị trí đó.

YÊU CẦU 2

Viết công thức toán học cho từng bước.

YÊU CẦU 3

Dry-run bằng tay với dữ liệu:

Sản phẩm A:

Số lượng: 2
Giá: 400,000
Giảm giá trực tiếp: 10%

Sản phẩm B:

Số lượng: 1
Giá: 300,000
Không giảm giá

Coupon:

Giảm 50,000
Điều kiện đơn tối thiểu 500,000

Khách hàng:

Hạng Gold

Khoảng cách giao hàng:

12 km

Hiển thị đầy đủ:

Công thức
Kết quả từng bước
Tổng tiền cuối cùng

YÊU CẦU 4

Sinh class Java OrderCalculator.

Yêu cầu:

Sử dụng BigDecimal.
Không sử dụng double hoặc float.
Có phương thức:

public BigDecimal calculateTotal(Order order)

Tách các hàm:

calculateProductDiscount()
calculateCoupon()
calculateLoyaltyDiscount()
calculateShippingFee()
calculateVAT()

Viết code theo chuẩn Spring Boot enterprise.

ĐỊNH DẠNG ĐẦU RA

Phân tích thứ tự xử lý
Công thức tính toán
Dry-run chi tiết
Java OrderCalculator hoàn chỉnh
Kết luận
3. Minh chứng chạy thực tế (Ví dụ phản hồi AI)
Phân tích thứ tự xử lý
Bước 1: Tính tổng tiền gốc

Cần xác định giá trị ban đầu của đơn hàng.

Original Total
= Σ(price × quantity)
Bước 2: Product Discount

Giảm giá trực tiếp thuộc về từng sản phẩm nên phải thực hiện trước.

Subtotal After Product Discount
= Original Total − Product Discounts
Bước 3: Coupon

Coupon áp dụng trên tổng đơn hàng sau giảm giá sản phẩm.

After Coupon
= Subtotal − Coupon Value
Bước 4: Loyalty Discount

Chiết khấu thành viên áp dụng sau Coupon.

After Loyalty
= After Coupon − Loyalty Discount
Bước 5: Shipping Fee

Xác định dựa trên:

Khoảng cách.
Điều kiện miễn phí vận chuyển.
Bước 6: VAT

VAT được tính sau khi đã xác định đầy đủ giá trị thanh toán và phí vận chuyển.

VAT = (Amount + Shipping) × 10%
Bước 7: Final Total
Final Total
= Amount + Shipping + VAT
Công thức chi tiết
Tổng tiền gốc
2 × 400,000 + 1 × 300,000
= 1,100,000
Product Discount

Sản phẩm A:

400,000 × 10%
= 40,000

2 sản phẩm:

40,000 × 2
= 80,000

Sau giảm giá:

1,100,000 − 80,000
= 1,020,000
Coupon

Đơn hàng:

1,020,000 > 500,000

Đủ điều kiện.

Coupon:

50,000

Sau Coupon:

1,020,000 − 50,000
= 970,000
Loyalty Discount

Khách hàng Gold:

970,000 × 5%
= 48,500

Sau Loyalty:

970,000 − 48,500
= 921,500
Shipping Fee

Khoảng cách:

12 km

Phí cơ bản:

30,000

Vượt:

12 − 10 = 2 km

Phụ phí:

2 × 5,000
= 10,000

Shipping:

40,000

Không được miễn phí vì:

921,500 < 1,000,000
VAT
VAT Base
= 921,500 + 40,000
= 961,500

VAT:

961,500 × 10%
= 96,150
Kết quả cuối cùng
Final Total
= 921,500
+ 40,000
+ 96,150

= 1,057,650 VND
Java OrderCalculator
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_RATE =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_RATE =
            new BigDecimal("0.10");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                calculateProductDiscount(order);

        subtotal =
                subtotal.subtract(calculateCoupon(order, subtotal));

        subtotal =
                subtotal.subtract(
                        calculateLoyaltyDiscount(
                                order,
                                subtotal));

        BigDecimal shipping =
                calculateShippingFee(
                        subtotal,
                        order.getDistanceKm());

        BigDecimal vat =
                calculateVAT(
                        subtotal.add(shipping));

        return subtotal
                .add(shipping)
                .add(vat)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProductDiscount(
            Order order) {

        BigDecimal total = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {

            BigDecimal itemTotal =
                    item.getPrice()
                            .multiply(
                                    BigDecimal.valueOf(
                                            item.getQuantity()));

            BigDecimal discount =
                    itemTotal.multiply(
                            item.getProductDiscountRate());

            total =
                    total.add(itemTotal.subtract(discount));
        }

        return total;
    }

    private BigDecimal calculateCoupon(
            Order order,
            BigDecimal subtotal) {

        if (subtotal.compareTo(
                new BigDecimal("500000")) < 0) {

            return BigDecimal.ZERO;
        }

        return order.getCouponAmount();
    }

    private BigDecimal calculateLoyaltyDiscount(
            Order order,
            BigDecimal subtotal) {

        switch (order.getMemberLevel()) {

            case GOLD:
                return subtotal.multiply(GOLD_RATE);

            case PLATINUM:
                return subtotal.multiply(PLATINUM_RATE);

            default:
                return BigDecimal.ZERO;
        }
    }

    private BigDecimal calculateShippingFee(
            BigDecimal subtotal,
            int distanceKm) {

        if (subtotal.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        BigDecimal fee =
                new BigDecimal("30000");

        if (distanceKm > 10) {

            fee = fee.add(
                    BigDecimal.valueOf(
                            (distanceKm - 10) * 5000L));
        }

        return fee;
    }

    private BigDecimal calculateVAT(
            BigDecimal amount) {

        return amount.multiply(VAT_RATE);
    }
}