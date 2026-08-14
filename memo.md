# Memo Teardown — Figma

**Nhóm:** Công ty TNHH 1 thành viên  
**Thành viên:** Nguyễn Tri Trung

**Vì sao chọn sản phẩm này:** 
trong quá trình là PJ nhóm em có tìm hiểu và sử dụng figma, và đây là 1 sản phẩm rất thú vị với nhiều tính năng được cập nhật liên tục, nhưng em muốn biết thêm về khả năng của figma nên đây là cơ hội thích hợp để tìm hiểu kỹ về figma

**§1. Timeline các cập nhật lớn**

| time | update | context | nguyên lý | Link |
|---|---|---|---|---|
| tháng 6 năm 2023 | Figma công bố mua lại Diagram để xây dựng đội ngũ AI nội bộ | Framer ngay lập tức ra mắt tính năng Prompt-to-Website | cho phép dựng trang web hoàn chỉnh bằng câu lệnh, trang web tạo ra bằng AI của Framer có khả năng co giãn (responsive) cực kỳ chính xác | https://www.figma.com/blog/ai-the-next-chapter-in-design/ |
| tháng 6 năm 2024 | Figma chính thức tung ra bộ tính năng Figma AI (Make Design, Visual Search, Auto-rename layers) | Galileo AI tung ra bản cập nhật lớn cho phép tạo giao diện có độ phân giải cao và xuất trực tiếp thành file Figma sạch lỗi | Nguyên lý cốt lõi là dịch chuyển mô tả văn bản thành cấu trúc các vector Figma layer có tổ chức, giúp bản thiết kế xuất ra không bị lỗi layer lộn xộn | https://www.figma.com/blog/config-2024-recap/ |
| tháng 5 năm 2025 | Figma ra mắt Figma Sites, Figma Make và Figma Buzz | Framer tung ra Framer Workshop và Wireframer | Mọi thành phần trên canvas của Framer thực chất đã là một React node, AI của Framer Workshop chỉ việc viết thêm code bổ sung trực tiếp vào các node này | https://www.figma.com/blog/config-2025-recap/ | Thâu tóm Weavy và tích hợp đa phương tiện | Adobe nâng cấp mô hình Firefly Vector trên Illustrator và Photoshop | AI của Adobe sinh ra các hình vẽ vector thực thụ, có thể co giãn vô hạn mà không bị vỡ và cho phép designer chỉnh sửa từng nốt điểm neo (anchor points) một cách dễ dàng | https://www.figma.com/blog/welcome-weavy-to-figma/ |
| tháng 5 năm 2026 | Figma chính thức thay thế Make Design bằng First Draft | AIDesigner giới thiệu tính năng Website Cloner | AI của AIDesigner hoạt động bằng cách sử dụng một trình duyệt ẩn danh (headless browser) để phân tích cấu trúc DOM (HTML/CSS) của trang web mục tiêu, dịch ngược (decompile) các thẻ code này thành các layer vector tương ứng trên canvas thiết kế | https://www.figma.com/blog/introducing-figma-mcp-server/ |
| tháng 6 năm 2026 | Figma công bố Code Layers và Figma Agent | Brilliant.design chính thức ra mắt và được cung cấp hoàn toàn miễn phí | Mô tả những gì bạn muốn, tinh chỉnh nó tại chỗ và mang nó đi bất cứ đâu. Các vector thật, có thể chỉnh sửa ở mọi bước. Không có mockup, không có HTML với một số công tắc bật/tắt. | https://www.figma.com/blog/config-2026-recap/ |



**Vì sao chọn những mốc này:** (2–3 câu — đâu là mốc nhóm đã loại ra và vì sao)

**§2. Tệp user & JTBD**

| | Early adopters | Tệp hiện tại |
|---|---|---|
| **Đặc điểm** | - Các UI/UX Designer, Product Designer đời đầu (giai đoạn 2016 - 2018).<br>- Làm việc tại các startup công nghệ năng động, các agency thiết kế hoặc các đội ngũ làm việc từ xa (remote-first).<br>- Sử dụng đa dạng hệ điều hành (Windows, macOS, Linux) và có nhu cầu thiết kế đồng bộ.<br>- Nhạy bén với công nghệ mới, chấp nhận lỗi vặt ban đầu để đổi lấy khả năng cộng tác tức thời. | - Tệp người dùng mở rộng tới mọi vai trò trong quy trình phát triển sản phẩm: UI/UX Designer, Frontend Developer, Product Manager (PM), Marketer, Copywriter, Business Analyst.<br>- Mọi cấp độ kỹ năng từ nghiệp dư, sinh viên đến chuyên gia tại các tập đoàn lớn.<br>- Người dùng phi kỹ thuật/phi thiết kế sử dụng Figma cho các công việc hàng ngày (làm slide thuyết trình bằng Figma Slides, xây dựng trang web nhanh bằng Figma Sites). |
| **JTBD chính** | - **Cộng tác thời gian thực:** Giúp tôi và đội ngũ có thể đồng thiết kế và phản hồi trực tiếp trên cùng một canvas để đẩy nhanh tốc độ duyệt sản phẩm.<br>- **Đa nền tảng và dễ tiếp cận:** Giúp tôi truy cập và chỉnh sửa file thiết kế từ bất kỳ máy tính nào thông qua trình duyệt mà không cần cài đặt phần mềm nặng nề.<br>- **Đồng bộ hóa quy trình:** Giúp tôi gom thiết kế và làm prototype cơ bản vào cùng một công cụ để giảm thiểu chuyển đổi qua lại. | - **Rút ngắn khoảng cách Thiết kế - Code (Design-to-Code):** Giúp lập trình viên và designer chuyển đổi các layer thiết kế thành mã nguồn sạch có cấu trúc (Code Layers, Figma Agent), giảm thiểu code giao diện thủ công.<br>- **Tối ưu năng suất nhờ AI:** Giúp tôi tạo nhanh wireframe ban đầu (First Draft/Make Design), tự động dọn dẹp đặt tên layer (Auto-rename), và tìm kiếm tài nguyên thiết kế tương đồng (Visual Search).<br>- **Không gian làm việc toàn diện cho doanh nghiệp:** Giúp tôi thiết kế sản phẩm, thuyết trình ý tưởng (Figma Slides), dựng trang web trực tiếp (Figma Sites) một cách đồng bộ nhất quán từ cùng một Design System. |
| **Trước đó họ làm bằng cách nào** | - Thiết kế offline bằng Sketch (chỉ chạy trên macOS), Adobe Photoshop, Adobe Illustrator.<br>- Chia sẻ file thiết kế qua Dropbox, Google Drive hoặc Git, dẫn tới tình trạng hỗn loạn phiên bản (ví dụ: `final_v2_edit_final.sketch`).<br>- Sử dụng các công cụ trung gian (như Zeplin, InVision, Avocode) để bàn giao thông số thiết kế (handoff) cho lập trình viên.<br>- Phản hồi qua email, Slack hoặc chụp ảnh màn hình ghi chú thủ công. | - Dành nhiều giờ tự dựng khung dây (wireframe), đặt tên layer thủ công và tìm kiếm các thành phần (components) trong thư viện lớn.<br>- Developer phải đo đạc thủ công và phỏng đoán khoảng cách để tự code giao diện từ đầu.<br>- Làm slide thuyết trình trên Google Slides hoặc PowerPoint riêng biệt, dễ dẫn đến lệch chuẩn thiết kế so với Design System của sản phẩm.<br>- Muốn dựng website nhanh phải chuyển sang các công cụ no-code khác (Framer, Webflow) gây rủi ro lệch chuẩn thiết kế hoặc phải lập trình riêng từ đầu. |

**Dịch chuyển tệp:** cột mốc em nghĩ ảnh hương nhất là tháng 6 năm 2024 vì có sao vụ dính bản quyền với phần mềm dự báo thời tiết em thấy figma đề ra nhiều định hướng để thay đổi nhận diện thương hiệu, cố gắng để tránh lặp lại sự cố đó

**Switching cost (map 4 forces):** điều giữ họ ở lại theo em có lẽ là hệ sinh thái của figma khá lớn với khả năng publish nên có nhiều nguồn tham khảo, ngoài ra có 1 phần liên quan đến tính con người là quen làm vc với figma rồi nên khó để thay đổi. Còn thứ mà đẩy người dùng đi có lẽ là thiếu khả năng flexible, figma make chỉ hiện thực hóa prompt, không chỉnh chay được.

**§3. Ba dự đoán hướng đi (6–12 tháng tới)**

**Dự đoán 1** *(loại: mở rộng tính năng / đe dọa Big Tech)*
- **Dự đoán:** Figma sẽ nâng cấp bộ công cụ AI từ việc chỉ tạo khung hình tĩnh (First Draft) sang khả năng tạo giao diện động có tính năng tương tác thực tế và liên kết dữ liệu thực (real data binding), cho phép xuất trực tiếp thành các Code Layers sạch, tương thích hoàn toàn với các framework frontend phổ biến.
- **Lập luận:** Dẫn chứng từ mốc **tháng 5/2026 và tháng 6/2026** (§1), Figma đã thay thế Make Design bằng First Draft (sau sự cố bản quyền thiết kế giao diện thời tiết năm 2024) và giới thiệu Code Layers kết hợp Figma Agent. Điều này hướng đến giải quyết bài toán cốt lõi của tệp hiện tại (§2) - nơi các Frontend Developer chiếm phần lớn và có JTBD chính là "Rút ngắn khoảng cách Thiết kế - Code". Việc nâng cấp này cũng giải quyết lực cản trong phần **Switching cost**: người dùng chê AI của Figma thiếu linh hoạt và khó "chỉnh chay", bằng cách cung cấp các vector/code có thể can thiệp sâu thay vì chỉ sinh mockup đóng gói sẵn.

**Dự đoán 2** *(loại: mở rộng segment / đe dọa Big Tech)*
- **Dự đoán:** Figma sẽ tiếp tục phát triển Figma Sites và Figma Slides thành các công cụ độc lập mạnh mẽ hỗ trợ no-code/low-code, cạnh tranh trực tiếp với các nền tảng như Framer, Canva và PowerPoint để thâu tóm nhóm người dùng phi kỹ thuật (non-designers).
- **Lập luận:** Dựa trên cột mốc **tháng 5/2025** (§1), Figma ra mắt Figma Sites, Figma Make, Figma Buzz và thâu tóm Weavy. Tệp người dùng hiện tại (§2) đã mở rộng đáng kể sang PM, Marketer, BA. JTBD của họ là làm slide thuyết trình và dựng web nhanh mà không muốn phải học các công cụ lập trình phức tạp. Bằng cách tích hợp sâu các tính năng này với cùng một Design System sẵn có của doanh nghiệp, Figma sẽ giảm thiểu rủi ro lệch chuẩn thiết kế khi chuyển đổi công cụ và giữ chân toàn bộ tổ chức trong hệ sinh thái của mình.

**Dự đoán 3** *(loại: mô hình kiếm tiền / hệ sinh thái)*
- **Dự đoán:** Figma sẽ thương mại hóa sâu hơn Dev Mode bằng cách tạo dựng một chợ ứng dụng tác nhân AI (Figma Agent Marketplace) dựa trên giao thức MCP (Model Context Protocol), cho phép bên thứ ba phát triển và bán các Agent chuyên biệt giúp dịch chuyển thiết kế thành code theo chuẩn riêng của từng doanh nghiệp.
- **Lập luận:** Cột mốc **tháng 5/2026** (§1) đánh dấu việc Figma giới thiệu Figma MCP Server, cho phép kết nối dữ liệu canvas trực tiếp với các mô hình ngôn ngữ lớn (LLM) bên ngoài. Đồng thời, tệp hiện tại (§2) yêu cầu sự linh hoạt cao trong việc tùy biến thiết kế thành code. Việc tạo ra một Marketplace cho các Figma Agent sẽ giúp giải quyết bài toán tùy biến sâu (customization) của từng doanh nghiệp mà bản thân Figma không thể tự xây dựng hết, đồng thời tạo ra một nguồn doanh thu mới bền vững bên cạnh gói Subscription truyền thống.

**§4. AI Log**

| Việc | AI làm hay nhóm làm? | em kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Phân tích tệp người dùng & JTBD | AI phác thảo cấu trúc chi tiết (Đặc điểm, JTBD, Phương pháp trước đó). em tự nhận định về phần dịch chuyển tệp (mốc 2024) và chi phí chuyển đổi (Switching cost). | em đối chiếu các phân tích đặc điểm người dùng của AI với thực tế trải nghiệm Figma của mình, kiểm chứng và hiệu chỉnh cho khớp với tác động của sự cố thiết kế app thời tiết năm 2024 cũng như các rào cản thao tác trực tiếp của Figma AI. |
| Đưa ra 3 dự đoán hướng đi (6–12 tháng tới) | em | em kiểm chứng các lập luận của AI bằng cách đối chiếu ngược lại với danh sách các mốc cập nhật thực tế ở §1 (Weavy, MCP Server, Code Layers) và phản hồi của người dùng ở §2 xem các dự báo có tính thực tiễn và logic hay không. |
