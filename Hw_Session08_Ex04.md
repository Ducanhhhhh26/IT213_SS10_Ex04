# BÀI 4: Giám Sát Chi Phí & Phân Tích Latency

## 1. Đề bài & Case Study
* **Case Study**: Phân hệ Trợ lý ảo Giao dịch RikkeiPay.
* **Bối cảnh**: Ban giám đốc RikkeiPay yêu cầu xuất báo cáo chi tiết về chi phí trung bình mỗi lượt gọi AI, so sánh chi phí các mô hình (Gemini-2.5-Flash vs DeepSeek-V3) và phân tích latency RAG.
* **Vấn đề**: Nghiên cứu cơ chế đếm token, cấu hình bảng giá và phân tích latency để tối ưu hóa bottleneck hệ thống.

---

## 2. Khung làm bài của sinh viên

### 2.1 Cơ Chế Token & Cost Tracking Trên Langfuse

#### 1. Cơ chế Langfuse tự động đếm token từ Spring AI
* **Cách thức hoạt động**: Khi Spring AI gửi truy vấn đến một mô hình LLM (như OpenAI, Gemini, hay Azure OpenAI), phản hồi trả về từ API của nhà cung cấp luôn đính kèm siêu dữ liệu về lượng token tiêu thụ (Usage Metadata). Spring AI tự động đọc và map dữ liệu này vào lớp `ChatResponse.getMetadata().getUsage()`.
* **Tự động liên kết**: Langfuse Spring AI Integration (hoặc thông qua Interceptors/Aspects giám sát) sẽ bắt lấy `Usage` này và tự động gửi 3 tham số: `promptTokens` (input), `completionTokens` (output) và `totalTokens` lên Langfuse Server dưới dạng các trường tương ứng trong Span/Generation.
* **Cơ chế Fallback**: Đối với các dòng model chạy local hoặc không hỗ trợ gửi metadata token trong API phản hồi, Langfuse Server được trang bị bộ đếm token nội bộ (sử dụng thư viện `tiktoken` cho các model dòng GPT, hoặc thuật toán đếm ký tự thô tỷ lệ 1 token ≈ 4 ký tự đối với các model tùy biến khác).

#### 2. Thiết lập bảng giá Model tùy chỉnh (Custom Model Prices) trên Langfuse Dashboard
Để giám sát chi phí chính xác của các mô hình khác nhau (như **Gemini-2.5-Flash** hay **DeepSeek-V3**) trên giao diện Langfuse Dashboard, thực hiện các bước sau:
1. Truy cập vào **Langfuse Dashboard** -> Chọn dự án RikkeiPay -> Chọn mục **Settings** -> Điều hướng tới phần **Model Prices**.
2. Nhấn nút **Add Model Price** để tạo cấu hình giá mới:
   * **Model Name**: Điền chuỗi định danh mô hình khớp chính xác với trường `model` gửi từ mã nguồn Java (ví dụ: `gemini-2.5-flash` hoặc `deepseek-chat`).
   * **Match Pattern**: Sử dụng biểu thức chính quy (Regex) để khớp tên model, ví dụ: `(?i)deepseek-v3` hoặc `(?i)gemini-2.*`.
   * **Input Price (per 1M tokens)**: Thiết lập giá cho mỗi 1 triệu token đầu vào (ví dụ: Gemini-2.5-Flash là \$0.075, DeepSeek-V3 là \$0.14).
   * **Output Price (per 1M tokens)**: Thiết lập giá cho mỗi 1 triệu token đầu ra (ví dụ: Gemini-2.5-Flash là \$0.30, DeepSeek-V3 là \$0.28).
   * **Unit**: Chọn đơn vị tính toán (mặc định là `TOKENS`, hoặc `CHARACTERS` đối với một số mô hình ngôn ngữ tiếng Trung/Hàn).
   * **Start Date**: Chọn thời điểm bảng giá bắt đầu có hiệu lực.
3. **Kết quả**: Langfuse sẽ tự động nhân số lượng token trích xuất được từ trace với đơn giá đã cấu hình để tính toán ra `Cost` (chi phí USD) của từng giao dịch thực tế theo công thức: 
   $$\text{Cost} = (\text{Input Tokens} \times \text{Input Price}) + (\text{Output Tokens} \times \text{Output Price})$$

---

### 2.2 Hướng Dẫn Phân Tích Latency & Bottleneck Hệ Thống RAG

Hệ thống RAG của RikkeiPay bao gồm nhiều bước trung gian. Để xác định điểm nghẽn (bottleneck) nằm ở bước truy vấn cơ sở dữ liệu vector (**Retrieval**) hay bước sinh văn bản của LLM (**Generation**), chúng ta thực hiện phân tích biểu đồ dạng **Waterfall Trace** trên Langfuse:

```mermaid
gantt
    title Phân tích Tracing Biểu đồ Latency RAG (Tổng thời gian: 2500ms)
    dateFormat  X
    axisFormat %s
    section Parent Trace
    Giao dịch RikkeiPay Chatbot Query :active, 0, 2500
    section Child Spans
    Embedding Generation (LLM local) :critical, 0, 300
    Vector DB Retrieval (pgvector) :crit, 300, 1800
    LLM Generation (Gemini-2.5-Flash) : 1800, 2500
```

#### 1. Nhận diện Bottleneck tại bước Retrieval (Vector DB):
* **Biểu hiện trên Langfuse**: Khi click vào chi tiết một Trace, bạn sẽ thấy span con tên là `retrieval` hoặc `vector-db-search` chiếm tỷ trọng thời gian lớn nhất (như biểu đồ trên: chiếm **1500ms** trên tổng số **2500ms** của toàn bộ request).
* **Nguyên nhân**:
  * Chỉ mục vector (HNSW hoặc IVFFlat trong PostgreSQL pgvector) chưa được tạo hoặc bị phân mảnh.
  * Khoảng cách tìm kiếm vector lớn hoặc số lượng tài liệu cần lấy (`K-nearest neighbors`) quá nhiều.
  * Server cơ sở dữ liệu bị thiếu RAM hoặc CPU dẫn đến việc quét đĩa (disk read) bị chậm.
* **Giải pháp khắc phục**: Tối ưu lại chỉ mục cơ sở dữ liệu vector, giảm số lượng chunk tài liệu trả về (giảm K), hoặc sử dụng cơ chế cache kết quả tìm kiếm đối với các câu hỏi phổ biến.

#### 2. Nhận diện Bottleneck tại bước Generation (LLM):
* **Biểu hiện trên Langfuse**: Span con đại diện cho cuộc gọi LLM (thường là span loại `Generation` màu xanh lá cây hoặc xanh dương) chiếm hầu hết thời gian của trace (ví dụ: Retrieval chỉ mất 100ms nhưng Generation mất tới 2400ms).
* **Nguyên nhân**:
  * LLM sinh phản hồi quá dài (số lượng output token lớn) hoặc mô hình đang sử dụng có kích thước quá lớn (như DeepSeek-R1 chạy local trên phần cứng yếu).
  * API Cloud của nhà cung cấp (Google, DeepSeek) bị nghẽn mạng hoặc đang áp dụng cơ chế giới hạn băng thông (Rate Limiting).
* **Giải pháp khắc phục**: Bật tính năng Streaming (trả kết quả dạng stream thay vì đợi sinh xong toàn bộ), tối ưu hóa system prompt để LLM trả lời ngắn gọn, hoặc chuyển đổi sang mô hình có tốc độ suy luận nhanh hơn (như Gemini-2.5-Flash).

---

### 2.3 Mã Nguồn Java Gửi Token Usage Thủ Công

Trong trường hợp RikkeiPay sử dụng một mô hình ngôn ngữ nội bộ tự phát triển (Custom Model) hoặc kết nối qua một cổng API trung gian không hỗ trợ trả về siêu dữ liệu token tự động, chúng ta phải tự đếm số token và gửi dữ liệu usage này lên Langfuse theo cách thủ công.

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Generation;
import io.langfuse.client.model.Trace;
import io.langfuse.client.model.Usage;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.time.OffsetDateTime;
import java.util.UUID;

@Service
public class CustomModelTracingService {

    @Autowired
    private LangfuseClient langfuseClient;

    /**
     * Xử lý truy vấn AI sử dụng mô hình custom và báo cáo chi phí/token thủ công lên Langfuse.
     * 
     * @param userId Định danh người dùng
     * @param prompt Câu hỏi đầu vào
     */
    public void executeCustomLlmTransaction(String userId, String prompt) {
        String sessionId = UUID.randomUUID().toString();
        
        // 1. Khởi tạo Trace cha để giám sát luồng giao dịch tổng thể
        Trace trace = langfuseClient.trace(new Trace()
            .name("custom-llm-transaction")
            .userId(userId)
            .sessionId(sessionId)
        );

        OffsetDateTime startTime = OffsetDateTime.now();

        // 2. Thực hiện gọi API mô hình Custom nội bộ
        String systemInstruction = "Bạn là trợ lý AI ngân hàng.";
        String llmOutput = callInternalCustomModel(prompt, systemInstruction);
        
        OffsetDateTime endTime = OffsetDateTime.now();

        // 3. Tính toán số lượng Token thủ công (Ví dụ: Ước lượng dựa trên số ký tự hoặc dùng bộ Tokenizer)
        int inputTokens = countTokensManually(prompt + systemInstruction);
        int outputTokens = countTokensManually(llmOutput);

        // Tạo đối tượng Usage chứa thông số token
        Usage manualUsage = new Usage()
            .input(inputTokens)
            .output(outputTokens)
            .total(inputTokens + outputTokens);

        // 4. Gửi Span Generation lên Langfuse kèm theo cấu hình Usage thủ công
        Generation generation = langfuseClient.generation(new Generation()
            .traceId(trace.getId())
            .name("custom-model-inference")
            .model("rikkeipay-custom-v1") // Định danh model này để khớp với bảng giá trên Dashboard
            .input(prompt)
            .output(llmOutput)
            .startTime(startTime)
            .endTime(endTime)
            .usage(manualUsage) // Gửi usage thủ công ở đây
        );

        System.out.println("Gửi thông tin giám sát thành công cho Generation ID: " + generation.getId());
    }

    /**
     * Giả lập cuộc gọi tới API mô hình custom nội bộ của RikkeiPay.
     */
    private String callInternalCustomModel(String prompt, String instruction) {
        // Nghiệp vụ gọi API mô hình AI...
        return "Kết quả xử lý: Giao dịch chuyển khoản của bạn đã được ghi nhận trên hệ thống.";
    }

    /**
     * Thuật toán ước lượng/đếm token thủ công cho tiếng Việt.
     * Thông thường đối với tiếng Việt: 1 token ≈ 1.5 đến 2 ký tự (hoặc 1 từ tiếng Việt ~ 1.2 token).
     */
    private int countTokensManually(String text) {
        if (text == null || text.trim().isEmpty()) {
            return 0;
        }
        // Tính toán thô bằng cách chia độ dài chuỗi ký tự cho 2.5
        return (int) Math.ceil(text.length() / 2.5);
    }
}
```
