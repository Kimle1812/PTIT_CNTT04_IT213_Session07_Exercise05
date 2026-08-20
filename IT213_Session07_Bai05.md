### **Sơ đồ luồng xử lý dữ liệu ASCII**

Mã

\[Nhân viên CSKH gửi khiếu nại mới\]

                |

                v

        \[API Endpoint /complaints\]

                |

                v

      \[Embedding Model \-\> vector hóa\]

                |

                v

 \[PostgreSQL pgvector: Truy vấn Top-3 tương đồng \>=0.6\]

                |

        \+-------+-------+

        |               |

   \[Có kết quả\]     \[Không có kết quả\]

        |               |

        v               v

 \[Soạn Prompt\]   \[Phản hồi xin lỗi \+ chuyển tiếp\]

        |

        v

 \[ChatModel LLM sinh Draft Response\]

        |

        v

 \[Trả về ChatbotResponse: draftEmail \+ references\]

### **Giải pháp thiết kế phòng thủ dữ liệu**

* **Ngưỡng tương đồng (similarityThreshold \= 0.6)**: đảm bảo chỉ lấy các ticket thực sự gần nghĩa.  
* **Defensive validation**: nếu không có ticket nào đạt ngưỡng, **không gọi LLM** → tránh hallucination.  
* **Fallback**: trả về email xin lỗi chuẩn, thông báo chuyển tiếp cho chuyên viên cao cấp, references rỗng.  
* **Transactional(readOnly \= true)**: tối ưu hiệu năng truy vấn, tránh lock ghi.

### **Mã nguồn Java triển khai RAG Service & REST Controller**

java

// DTO cho ticket tham chiếu

public record TicketDto(

    String id,

    String content,

    double similarityScore

) {}

// DTO cho phản hồi chatbot

public record ChatbotResponse(

    String draftEmail,

    List\<TicketDto\> references

) {}

@Service

public class TicketRagService {

    private final VectorStore vectorStore;

    private final ChatModel chatModel;

    @Autowired

    public TicketRagService(VectorStore vectorStore, ChatModel chatModel) {

        this.vectorStore \= vectorStore;

        this.chatModel \= chatModel;

    }

    @Transactional(readOnly \= true)

    public ChatbotResponse handleComplaint(String complaintText) {

        // Tạo embedding và truy vấn vector store

        SearchRequest request \= SearchRequest.builder()

                .query(complaintText)

                .topK(3)

                .similarityThreshold(0.6)

                .build();

        List\<SearchResult\> results \= vectorStore.similaritySearch(request);

        if (results.isEmpty()) {

            // Defensive fallback

            String fallbackEmail \= """

                Kính gửi Quý khách,

                Chúng tôi rất tiếc vì sự cố này. Hiện chưa có giải pháp tự động phù hợp.

                Ticket sẽ được chuyển tiếp tới chuyên viên cao cấp để xử lý thủ công.

                Trân trọng.

                """;

            return new ChatbotResponse(fallbackEmail, List.of());

        }

        // Chuyển đổi kết quả thành TicketDto

        List\<TicketDto\> references \= results.stream()

                .map(r \-\> new TicketDto(r.getId(), r.getContent(), r.getScore()))

                .toList();

        // Soạn Prompt cho LLM

        String prompt \= """

            Bạn là chuyên gia CSKH. 

            Khiếu nại mới: %s

            Tham khảo các ticket cũ sau: %s

            Hãy soạn thư phản hồi gợi ý, lịch sự, chuyên nghiệp, 

            chỉ dựa trên thông tin có trong ticket tham chiếu.

            """.formatted(complaintText, references);

        ChatResponse llmResponse \= chatModel.call(

                new Prompt(prompt)

        );

        String draftEmail \= llmResponse.getResult().getOutputText();

        return new ChatbotResponse(draftEmail, references);

    }

}

@RestController

@RequestMapping("/complaints")

public class ComplaintController {

    private final TicketRagService ragService;

    @Autowired

    public ComplaintController(TicketRagService ragService) {

        this.ragService \= ragService;

    }

    @PostMapping

    public ResponseEntity\<ChatbotResponse\> handleComplaint(@RequestBody Map\<String, String\> payload) {

        String complaintText \= payload.get("complaint");

        ChatbotResponse response \= ragService.handleComplaint(complaintText);

        return ResponseEntity.ok(response);

    }

}

### **Giải trình chi tiết luồng xử lý & tối ưu hóa transaction**

* **Luồng xử lý**: API nhận khiếu nại → vector hóa → truy vấn pgvector → kiểm duyệt phòng thủ → soạn Prompt → gọi LLM → trả về Draft Response \+ references.  
* **Transactional(readOnly \= true)**: đảm bảo truy vấn vector store không lock ghi, tăng hiệu năng khi hệ thống phải xử lý nhiều khiếu nại đồng thời.  
* **Phòng thủ dữ liệu**: tránh trường hợp LLM tự bịa chính sách khi không có ngữ cảnh phù hợp.  
* **Thiết kế module hóa**: Service tách biệt logic RAG, Controller chỉ làm nhiệm vụ nhận request và trả response → dễ bảo trì, mở rộng.

  