## **Ý đồ thiết kế quy trình 3 bước**

Quy trình được chia thành 3 bước để mô phỏng đúng cách một System Designer làm việc với AI:

* **Bước 1:** Tìm hiểu các lựa chọn công nghệ và đánh đổi (Trade-offs) trước khi thiết kế hệ thống.  
* **Bước 2:** Phân tích các tình huống thực tế có thể xảy ra trong Production để đảm bảo hệ thống không mất dữ liệu và không xử lý trùng lặp.  
* **Bước 3:** Sau khi đã thống nhất kiến trúc, yêu cầu AI sinh mã nguồn Production-ready dựa trên các quyết định ở hai bước trước.

Cách tiếp cận này giúp AI suy luận từ mức kiến trúc → độ tin cậy → hiện thực hóa bằng code.

# **BƯỚC 1 – Prompt lựa chọn Message Broker**

### **Prompt**

Bạn là Senior System Architect chuyên thiết kế hệ thống E-Commerce quy mô lớn.

Bối cảnh:

Hệ thống SpeedyCart sử dụng Event-Driven Architecture.

Sau khi đơn hàng hoàn tất, hệ thống phát sinh sự kiện:

OrderCompletedEvent

Các Consumer gồm:

* Email Service  
* Loyalty Service  
* Warehouse Service

Nhiệm vụ:

* Đề xuất 2 giải pháp:  
  * Apache Kafka  
  * RabbitMQ  
* So sánh chi tiết về:  
  * Throughput  
  * Latency  
  * Scalability  
  * Message Retention  
  * Ordering  
  * Reliability  
  * Fault Tolerance  
  * Operational Complexity  
* Đưa ra phân tích Trade-offs.  
* Đề xuất giải pháp phù hợp nhất cho SpeedyCart.

## **Minh chứng phản hồi AI – Bước 1**

### **Apache Kafka**

Ưu điểm:

* Throughput cực cao.  
* Hỗ trợ hàng triệu message/ngày.  
* Dễ scale ngang.  
* Hỗ trợ replay event.

Nhược điểm:

* Khó vận hành hơn.  
* Yêu cầu nhiều tài nguyên.

### **RabbitMQ**

Ưu điểm:

* Dễ triển khai.  
* Latency thấp.  
* Routing linh hoạt.

Nhược điểm:

* Throughput thấp hơn Kafka.  
* Khả năng replay hạn chế.

### **So sánh**

* Kafka:  
  * Throughput: Rất cao  
  * Scalability: Rất cao  
  * Reliability: Cao  
  * Message Retention: Có  
* RabbitMQ:  
  * Throughput: Cao  
  * Scalability: Trung bình  
  * Reliability: Cao  
  * Message Retention: Hạn chế

### **Kết luận**

Đối với hệ thống E-Commerce có lượng đơn hàng lớn và nhiều Consumer độc lập:

Apache Kafka

là lựa chọn phù hợp hơn.

# **BƯỚC 2 – Prompt phân tích What-if Scenario**

### **Prompt**

Tiếp tục với kiến trúc Kafka ở bước trước.

Giả sử xảy ra tình huống:

Email Service bị sập trong 3 giờ

Hãy phân tích:

* Message có bị mất không?  
* Kafka xử lý như thế nào?  
* Khi Email Service hoạt động trở lại thì điều gì xảy ra?

Tiếp theo hãy giải quyết bài toán:

Mỗi đơn hàng chỉ được gửi đúng 1 email

Yêu cầu:

* Giải thích nguy cơ gửi trùng email.  
* Giải thích cơ chế At-least-once Delivery.  
* Đề xuất giải pháp Idempotency.  
* Sử dụng Redis làm Idempotency Key Store.  
* Thiết kế luồng xử lý.  
* Giải thích TTL cho Idempotency Key.

## **Minh chứng phản hồi AI – Bước 2**

### **Email Service sập 3 giờ**

Kafka vẫn lưu message trong Topic.

Ví dụ:

Retention \= 7 ngày

thì message vẫn tồn tại.

Không bị mất dữ liệu.

### **Khi Email Service hoạt động trở lại**

Consumer tiếp tục đọc từ Offset cũ.

Các email chưa gửi sẽ được xử lý tiếp.

### **Nguy cơ gửi trùng email**

Do Kafka sử dụng:

At-least-once Delivery

Một message có thể được gửi lại.

Ví dụ:

Email gửi thành công

↓

Consumer chưa kịp commit offset

↓

Service crash

↓

Message được đọc lại

Email bị gửi 2 lần.

### **Giải pháp Redis Idempotency**

Lưu:

processed:event:{eventId}

vào Redis.

Luồng:

Nhận Event

↓

Kiểm tra Redis

↓

Đã tồn tại → Bỏ qua

↓

Chưa tồn tại → Gửi Email

↓

Lưu EventId vào Redis

↓

Commit Offset

TTL đề xuất:

7 ngày

hoặc:

30 ngày

tùy chính sách doanh nghiệp.

# **BƯỚC 3 – Prompt sinh mã nguồn CoT**

### **Prompt**

Bạn là Senior Java Developer.

Hãy suy luận theo từng bước:

1. Nhận OrderCompletedEvent.  
2. Kiểm tra EventId trong Redis.  
3. Nếu đã xử lý:  
   * Ghi log.  
   * Bỏ qua.  
4. Nếu chưa xử lý:  
   * Gửi Email.  
5. Nếu gửi Email thành công:  
   * Lưu EventId vào Redis.  
   * Commit thành công.  
6. Nếu Mail Server lỗi:  
   * Retry tối đa 3 lần.  
7. Nếu vẫn thất bại:  
   * Chuyển sang Dead Letter Topic.

Yêu cầu kỹ thuật:

* Spring Boot 3.x  
* Kafka  
* RedisTemplate  
* @KafkaListener  
* @RetryableTopic  
* Dead Letter Queue  
* Lombok  
* @Slf4j  
* Production-ready

Trả về:

* OrderEventListener  
* Kafka Config cơ bản  
* Giải thích logic xử lý

## **Minh chứng phản hồi AI – Bước 3**

### **OrderEventListener**

package com.speedycart.listener;

import lombok.RequiredArgsConstructor;

import lombok.extern.slf4j.Slf4j;

import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.kafka.annotation.RetryableTopic;

import org.springframework.kafka.retrytopic.DltStrategy;

import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Component

@RequiredArgsConstructor

@Slf4j

public class OrderEventListener {

    private final RedisTemplate\<String, String\> redisTemplate;

    private final EmailService emailService;

    @RetryableTopic(

            attempts \= "3",

            dltStrategy \= DltStrategy.ALWAYS\_RETRY\_ON\_ERROR

    )

    @KafkaListener(

            topics \= "order-completed",

            groupId \= "email-service"

    )

    public void consume(

            OrderCompletedEvent event) {

        String key \=

                "processed:event:"

                        \+ event.getEventId();

        Boolean processed \=

                redisTemplate.hasKey(key);

        if (Boolean.TRUE.equals(processed)) {

            log.info(

                    "Duplicate event ignored. eventId={}",

                    event.getEventId()

            );

            return;

        }

        try {

            emailService.sendOrderConfirmation(

                    event

            );

            redisTemplate.opsForValue().set(

                    key,

                    "DONE",

                    7,

                    TimeUnit.DAYS

            );

            log.info(

                    "Email sent successfully. eventId={}",

                    event.getEventId()

            );

        } catch (Exception ex) {

            log.error(

                    "Mail server error. eventId={}",

                    event.getEventId(),

                    ex

            );

            throw ex;

        }

    }

}

### **Dead Letter Queue Consumer**

package com.speedycart.listener;

import lombok.extern.slf4j.Slf4j;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;

@Component

@Slf4j

public class OrderEventDltListener {

    @KafkaListener(

            topics \= "order-completed-dlt"

    )

    public void processDlt(

            OrderCompletedEvent event) {

        log.error(

                "Event moved to DLT. eventId={}",

                event.getEventId()

        );

        // Alert hoặc lưu DB

    }

}

### **Logic xử lý cuối cùng**

Order Service

      ↓

OrderCompletedEvent

      ↓

Kafka

      ↓

Email Consumer

      ↓

Redis Check

      ↓

Email Service

      ↓

Redis Save EventId

Nếu lỗi:

Retry lần 1

↓

Retry lần 2

↓

Retry lần 3

↓

DLQ

### **Kết luận**

* Kafka phù hợp hơn RabbitMQ cho SpeedyCart khi cần khả năng mở rộng lớn.  
* Redis được sử dụng làm Idempotency Key Store để chống gửi email trùng lặp.  
* Kafka Retry \+ DLQ giúp hệ thống chịu lỗi tốt và không làm mất sự kiện ngay cả khi Email Service hoặc Mail Server gặp sự cố.

