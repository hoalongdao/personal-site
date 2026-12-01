---
title: 'Anthropic tự hãm phanh: hoãn pretraining mô hình kế tiếp ít nhất 6 tuần, Claude tìm ra thuật toán tấn công lý thuyết vào nền tảng mã hóa hậu lượng tử'
date: '2026-12-01'
slug: 'anthropic-hoan-huan-luyen-6-tuan-claude-tim-ke-ho-ma-hoa'
excerpt: 'Hôm thứ Hai 30/11, Anthropic dời việc pretraining mô hình kế tiếp từ tháng 11 sang tháng 1 để siết bảo mật và alignment. Cùng ngày, một mô hình Claude chưa phát hành tìm ra một kết quả lý thuyết về mã hóa hậu lượng tử, chưa đe dọa hệ thống đang dùng. Cổ phiếu Anthropic tăng gần 16%.'
tags: ['anthropic', 'ai', 'an-toan-ai', 'ma-hoa', 'chung-khoan']
---

*Mike | 01/12/2026*

Một công ty AI vừa lên sàn, đang chạy đua với OpenAI, tự tuyên bố đi chậm lại. Cùng ngày, một mô hình Claude chưa phát hành tìm ra một kết quả lý thuyết về mã hóa hậu lượng tử, chưa đe dọa hệ thống đang dùng.

Đó là thứ Hai 30/11 của Anthropic.

## Hoãn ít nhất 6 tuần, không phải vì sự cố

CEO Dario Amodei công bố quyết định trong bài tiểu luận "We Must Pace the Frontier, Part 2". Anthropic dời việc pretraining mô hình kế tiếp ít nhất sáu tuần, từ tháng 11 sang tháng 1.

Pretraining là giai đoạn đầu, khi mô hình học các quy luật chung. Theo Amodei, khoảng thời gian thêm này dùng chủ yếu cho hai việc: bảo vệ trọng số mô hình (model weights) tốt hơn và nâng chất lượng alignment, tức làm cho AI hành xử đúng ý định của con người.

Ông nhấn mạnh quyết định là chủ động. Không có sự cố an toàn hay bảo mật nào xảy ra, cũng không có lo ngại đáng tin rằng sự cố đã xảy ra. Nếu đến tháng 1 tiến độ chưa đạt, Anthropic sẽ kéo dài thời gian hoãn.

Sáu tuần nghe ngắn. Amodei gọi đó là "rất đáng kể", vì các công ty AI hàng đầu của Mỹ hiếm khi cách nhau quá vài tháng, và hiếm khi đi trước mô hình Trung Quốc quá 6 đến 12 tháng.

Amodei cũng viết rằng vài tháng qua Anthropic đã chuyển hàng chục nhân viên kỹ thuật, chủ yếu từ các nhóm RL, pretraining và inference, sang alignment, bảo mật và giám sát. Hãng đang chuyển thêm hơn 100 người nữa.

## Giới hạn tốc độ cho AI tự cải tiến

Điểm nóng nhất trong bài viết là recursive self-improvement: AI dùng để xây thế hệ AI tiếp theo, rồi thế hệ đó lại xây thế hệ sau, không cần con người.

Amodei đề xuất luật áp một "thời gian chờ" khoảng 60 đến 90 ngày. Trong thời gian đó, mô hình mạnh vượt trội không được dùng để nâng năng lực cho mô hình tương lai. Anthropic tự áp dụng thử một phiên bản ngắn hơn: 14 ngày sau khi huấn luyện mỗi mô hình vượt ngưỡng năng lực, hãng sẽ không dùng nó cho nghiên cứu nhằm tăng năng lực thế hệ sau.

Bài viết nêu năm nguyên tắc cho luật AI: đánh giá rủi ro, kiểm thử và kiểm toán, đặt chuyên gia đánh giá ngay trong công ty, giới hạn tốc độ tự cải tiến, và điều tiết nhịp phát triển. Amodei muốn luật liên bang là "mức sàn", các bang được quyền đi xa hơn.

Anthropic không đứng một mình. Theo Axios, cùng ngày Sam Altman và Greg Brockman của OpenAI đăng bài đề xuất giới hạn mức thông minh của siêu trí tuệ.

## Claude và mã hóa hậu lượng tử

Cũng thứ Hai, Anthropic công bố một mô hình Claude chưa phát hành đã tìm ra một thuật toán tấn công lý thuyết vào một số bài toán lattice có cấu trúc. Đây là nền tảng của ML-KEM và ML-DSA, hai chuẩn mã hóa hậu lượng tử được chính phủ Mỹ thúc đẩy để chống máy tính lượng tử tương lai.

Đừng hoảng. Anthropic nói họ đã thử mở rộng phương pháp thành tấn công thực tế vào các hệ thống đang dùng rộng rãi, và không làm được. Nhóm chuyên gia Cryptography Incident Review Group, được Anthropic chia sẻ kết quả từ ngày 16/11, viết rằng thuật toán là thuật toán lượng tử. Áp vào ML-KEM và ML-DSA hiện tại, nó tốn tính toán nhiều hơn hẳn các cách tấn công đã biết. Ngay cả 2^1000 phép tính lượng tử cũng còn thấp hơn xa chi phí của nó với bộ tham số nhỏ nhất.

Vậy tại sao đáng lo? Anthropic thừa nhận kết quả làm giảm "niềm tin dài hạn" vào lattice có cấu trúc. Nhóm chuyên gia viết rằng có lý do để tin cuộc tấn công sẽ được cải thiện trong thời gian tới.

"Đây là một kết quả lý thuyết lớn", giáo sư Bart Preneel của KU Leuven nói với Reuters. Nhưng sẽ cần "nhiều đột phá nữa" trước khi nó thành mối đe dọa thật.

Lời khuyên chung: không dừng chuyển đổi. Nhóm chuyên gia cảnh báo trì hoãn chỉ khiến thế giới dựa lâu hơn vào các hệ thống cũ, vốn bị máy tính lượng tử phá với tài nguyên ít hơn nhiều.

## Phố Wall phản ứng ngược đời

Tuyên bố tự đi chậm, nhưng cổ phiếu Anthropic vẫn tăng gần 16% trong phiên thứ Hai, đóng cửa 106,45 USD, theo CNBC. Investopedia ghi nhận đó là phiên tăng tiếp theo sau mức tăng 11% hôm thứ Sáu, đóng cửa 91,88 USD.

Cùng ngày, Thủ tướng Anh Andy Burnham dẫn cảnh báo của Viện An ninh AI khi nói với nghị sĩ rằng năng lực AI có thể tiến nhanh hơn khả năng kiểm soát của con người. Ông cho biết riêng tháng 11, số vụ tấn công mạng có AI hỗ trợ báo về Trung tâm An ninh mạng Quốc gia Anh nhiều hơn sáu tháng trước đó cộng lại.

Câu hỏi giờ là tháng 1. Nếu Anthropic bắt đầu pretraining đúng hẹn, sáu tuần chỉ là một khoảng nghỉ. Nếu hãng gia hạn, đối thủ sẽ phải chọn: đi chậm theo, hay tận dụng khoảng trống.

*Không phải lời khuyên đầu tư.*

## Nguồn

- [Dario Amodei: We Must Pace the Frontier, Part 2 (11/2026)](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- [Politico về quyết định hoãn pretraining mô hình kế tiếp của Anthropic (30/11/2026)](https://www.politico.com/news/2026/11/30/anthropic-amodei-self-improving-ai-01184892)
- [Axios: Anthropic CEO delays model training, urges AI guardrails (30/11/2026)](https://www.axios.com/2026/11/30/amodei-new-essay-pacing-ai-delay)
- [AP: Anthropic delays the training of its latest AI model (30/11/2026)](https://apnews.com/article/anthropic-amodei-ai-slowdown-ef0593546fb705014b86591e35887f81)
- [Reuters về công bố của Anthropic về mã hóa hậu lượng tử (30/11/2026)](https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/)
- [BBC: Anthropic says it has found theoretical weaknesses in encryption technology (01/12/2026)](https://www.bbc.com/news/articles/c6y80vl349zko)
- [Cryptography Incident Review Group: Initial Assessment of Anthropic's Findings on Lattice Cryptography (30/11/2026)](https://cirg.org/statements/1/)
- [CNBC: Nasdaq rises more than 1% Monday, but index posts back-to-back monthly losses (30/11/2026)](https://www.cnbc.com/2026/11/29/stock-market-today-live-updates.html)
- [Investopedia: Markets News, Nov. 30, 2026 (30/11/2026)](https://www.investopedia.com/stock-market-today-dow-jones-s-and-p-500-nasdaq-11302026-12288712)
- [Reuters: UK PM cites warning AI capabilities could outpace human control (30/11/2026)](https://www.reuters.com/5f374b32b07b/technology/uk-pm-cites-warning-ai-capabilities-could-outpace-human-control-2026-11-30/)
- [GOV.UK: Prime Minister Andy Burnham on keeping humans in control of AI (30/11/2026)](https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai)
- [BBC về số vụ tấn công mạng có AI hỗ trợ báo về NCSC (30/11/2026)](https://www.bbc.co.uk/news/articles/cmx28pdqp3r3o)
