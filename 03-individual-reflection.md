# 03 — Individual Reflection

## Đóng góp cá nhân trong nhóm

| Hoạt động | Tôi đã làm gì? | Kết quả |
|---|---|---|
| Scan cá nhân | Scan 8 vấn đề trong bối cảnh lớp AI Practical Competency Program có nhiều học viên, TA/Lab Coach có hạn. Các vấn đề gồm hỏi trùng thông tin, lỗi code thiếu context, dữ liệu lớp phân tán, feedback loop yếu, ưu tiên câu hỏi mơ hồ, phân loại câu hỏi kém, xu hướng chọn Agent quá sớm và TA phải đọc lại nhiều đoạn chat để nối ngữ cảnh. | Nhóm có danh sách candidate đủ rộng trước khi hội tụ, không nhảy thẳng vào “xây chatbot AI”. |
| Chọn top 3 | Chọn 3 vấn đề mạnh nhất: lỗi code thiếu context, phân loại câu hỏi kém, và thông tin lớp bị phân tán. | Nhóm có cơ sở so sánh các vấn đề theo actor, workflow, bottleneck và khả năng đo lường. |
| Pitch vấn đề | Pitch vấn đề “học viên gửi lỗi code/setup nhưng thiếu traceback, code, file/cell, môi trường, package version hoặc bước đã thử”. | Vấn đề được nhóm chọn làm hướng chính cho bài nhóm. |
| Challenge scope | Phản biện hướng làm “AI TA tự sửa lỗi” vì scope rộng và rủi ro cao. | Nhóm thu hẹp từ “AI trả lời mọi câu hỏi” thành “AI Intake Assistant” hỗ trợ bước đầu vào. |
| Workflow | Mô tả current workflow: học viên gặp lỗi → gửi ảnh/mô tả ngắn → TA phát hiện thiếu thông tin → TA hỏi lại → học viên bổ sung → TA mới phân tích lỗi. | Nhóm xác định bottleneck chính nằm ở bước thiếu context và hỏi lại nhiều vòng. |
| Future workflow | Đề xuất future workflow: form/checklist ngắn → AI kiểm tra thiếu context → AI hỏi lại phần thiếu → AI phân loại lỗi → AI tạo summary cho TA → TA review/trả lời. | Nhóm có solution cụ thể, không mơ hồ kiểu “xây chatbot”. |
| Rule / Workflow / Agent | Lập luận rằng bài toán phù hợp nhất với Workflow + AI Intake, chưa cần Agent tự chủ hoàn toàn. | Nhóm thống nhất chọn Workflow vì có luồng rõ, có human boundary và dễ pilot. |
| Quick validation | Đề xuất câu hỏi interview TA/học viên để kiểm tra tỷ lệ câu hỏi thiếu context, số vòng hỏi lại và thông tin hay thiếu nhất. | Nhóm có cách lấy baseline thay vì chỉ dựa vào cảm giác. |
| Human boundary | Đề xuất AI không tự sửa bài, không tự chấm bài, không xử lý khiếu nại điểm, không đoán khi thiếu dữ liệu và phải chuyển TA khi confidence thấp. | Giải pháp an toàn hơn và phù hợp với bối cảnh lớp học. |

## Bảng dùng AI trong quá trình làm bài

| Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai / hời hợt ở đâu? | Tôi sửa gì? |
|---|---|---|---|---|
| Scan | Nhờ AI giúp mở rộng danh sách vấn đề có thể gặp trong lớp AI đông học viên. | Giúp gợi ý thêm các lens như lặp lại, thiếu context, dữ liệu phân tán, feedback loop, phân loại câu hỏi. | Một số gợi ý quá chung hoặc dễ biến thành “chatbot hỗ trợ học viên” mà chưa có workflow rõ. | Chỉ giữ các vấn đề có actor rõ, dấu hiệu quan sát được và có thể đo bằng log/chat/poll. |
| Chọn top 3 | Nhờ AI hỗ trợ so sánh các problem theo actor, workflow, impact, khả năng đo lường và scope lab. | Giúp nhìn ra vấn đề “lỗi code thiếu context” mạnh hơn vì bottleneck cụ thể và gần trải nghiệm lớp học. | AI có lúc đề xuất chọn vấn đề rộng hơn như RAG Q&A hoặc Agent hỗ trợ toàn bộ lớp. | Thu hẹp lại vào lỗi code/setup/API/test vì đây là scope rõ và có thể pilot nhỏ. |
| Problem Card | Nhờ AI chuyển vấn đề thành cấu trúc Problem Card: actor, current workflow, bottleneck, impact, success metric, non-AI alternative và AI hypothesis. | Giúp bài viết mạch lạc hơn, tránh mô tả rời rạc. | Một số câu ban đầu nghe như đã có dữ liệu thống kê thật dù nhóm chưa đo Discord/chat log. | Sửa lại thành baseline mô phỏng hoặc quick validation cần kiểm chứng, không trình bày như số liệu chính thức. |
| Workflow diagram | Nhờ AI chuyển luồng hiện tại và tương lai thành ASCII/Mermaid. | Nhanh hơn khi minh họa current-state và future-state. | Mermaid đôi khi render không giống format bài mẫu; ASCII cần căn lại để đọc được trong Markdown. | Chọn dùng code block `text` cho flow ASCII khi muốn giống bài mẫu, và dùng Mermaid khi cần sơ đồ flowchart. |
| Research | Nhờ AI gợi ý các nguồn/pattern tương tự như GitHub Issue Forms, Stack Overflow Minimal Reproducible Example, bug triage, AI support trong Discord/Slack. | Giúp nhận ra pattern chung: cần schema/checklist, routing, confidence gate và human review. | Có nguy cơ AI đưa claim quá mạnh hoặc số liệu tiết kiệm thời gian không có nguồn rõ. | Chỉ giữ các ý pattern an toàn: form/checklist, minimal reproducible example, routing, human-in-the-loop, không dùng claim không kiểm chứng. |
| Quick validation | Nhờ AI đề xuất câu hỏi interview TA/học viên và bảng tín hiệu xác nhận/phản bác. | Giúp validation có cả mặt xác nhận và mặt phản bác, tránh chỉ cố chứng minh ý tưởng mình chọn. | AI có thể viết câu hỏi quá dài, không phù hợp poll nhanh trong lớp. | Rút gọn câu hỏi thành các câu đo được: % câu hỏi phải hỏi lại, số vòng hỏi lại, thông tin hay thiếu nhất, mức độ đáng giải quyết. |
| Group statement | Nhờ AI chỉnh câu chữ cho formal và giống format bài mẫu. | Giúp bài nhóm có cấu trúc rõ hơn: convergence, validation, research, workflow, decision. | AI đôi khi viết quá dài hoặc làm solution trông như đã triển khai thật. | Giữ phrasing ở mức “pilot”, “mô phỏng hợp lý”, “target kỳ vọng”, không nói quá mức triển khai. |
| Reflection | Nhờ AI hỗ trợ hệ thống hóa lại vai trò cá nhân và bài học. | Giúp tôi không chỉ kể lại công việc mà còn rút ra bài học về Product Thinking, Workflow và AI boundary. | AI có thể viết quá chung chung, không gắn với việc tôi thật sự làm trong nhóm. | Sửa lại theo đúng các phần tôi tham gia: scan 8 vấn đề, pitch lỗi code thiếu context, workflow, quick validation và Rule/Workflow/Agent. |

## Bài học cá nhân

- Problem tốt không phải là problem nghe “AI” nhất, mà là problem có **actor rõ, workflow rõ, bottleneck rõ và metric đo được**.
- Nếu chỉ nói “xây chatbot AI cho học viên”, bài toán quá rộng. Khi viết lại thành “AI Intake Assistant cho lỗi code thiếu context”, bài toán cụ thể hơn và dễ quyết định hơn.
- Không nên nhảy thẳng lên Agent. Với bài toán này, luồng xử lý khá cố định: nhận câu hỏi → kiểm tra context → hỏi lại nếu thiếu → phân loại → chuyển TA. Vì vậy **Workflow + AI Intake** hợp lý hơn full Agent.
- Rule/checklist vẫn rất quan trọng. AI không thay thế hoàn toàn rule, mà nên đứng trên một checklist tối thiểu để hỏi lại linh hoạt hơn.
- Human boundary là phần bắt buộc trong AI Product. AI không nên tự sửa bài, không tự chấm bài, không đoán khi thiếu traceback/code/env, và phải chuyển TA khi confidence thấp.
- UX ảnh hưởng trực tiếp đến việc học viên có dùng hay không. Nếu form quá dài, học viên có thể ngại điền. Vì vậy future workflow phải nhẹ: hỏi thông tin tối thiểu trước, sau đó AI hỏi bổ sung theo từng lỗi.
- Research không phải để copy một tool có sẵn, mà để học pattern: GitHub Issue Forms cho thấy sức mạnh của schema; Stack Overflow MRE cho thấy câu hỏi code cần context; các hệ thống triage cho thấy cần routing và human review.

## Nếu làm lại

```text
Nếu làm lại, tôi sẽ validate bằng dữ liệu thật sớm hơn.

Cụ thể, tôi sẽ lấy 20–30 câu hỏi lỗi code/setup gần nhất trong group chat hoặc lab chat rồi đánh dấu:
1. Câu hỏi có thiếu full traceback không?
2. Có thiếu đoạn code liên quan không?
3. Có thiếu file/cell đang chạy không?
4. Có thiếu môi trường chạy hoặc package version không?
5. TA phải hỏi lại mấy vòng trước khi đủ context?
6. Mất bao lâu từ lúc học viên hỏi đến lúc TA có thể bắt đầu xử lý?
7. Case nào AI có thể intake được, case nào phải chuyển TA ngay?

Nếu dữ liệu cho thấy phần lớn câu hỏi thật sự thiếu context, nhóm sẽ giữ hướng AI Intake Assistant.
Nếu dữ liệu cho thấy câu hỏi đã đủ context nhưng TA vẫn chậm vì lỗi quá khó, nhóm nên chuyển trọng tâm sang routing, knowledge retrieval hoặc ưu tiên câu hỏi.
```

## Kết luận cá nhân

Sau bài lab này, tôi hiểu rõ hơn cách biến một yêu cầu mơ hồ thành problem statement có thể triển khai. Giá trị chính của đề tài nhóm không nằm ở việc tạo một chatbot trả lời càng nhiều càng tốt, mà nằm ở việc thiết kế một lớp intake thông minh để làm sạch đầu vào trước khi TA xử lý.

Tôi cho rằng hướng **AI Intake Assistant cho lỗi code trong lab** là phù hợp vì scope đủ nhỏ, pain rõ, có thể đo bằng số vòng hỏi lại và tỷ lệ câu hỏi đủ context, đồng thời có human boundary rõ. AI không thay TA, mà giúp TA nhận được câu hỏi đầy đủ hơn, giảm back-and-forth và giúp học viên biết cách mô tả lỗi tốt hơn.
