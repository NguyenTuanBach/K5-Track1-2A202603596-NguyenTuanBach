# Teardown: Lovable, lớp bọc mỏng hay dày?

- **Sản phẩm:** Lovable (lovable.dev), dựng và chạy web app bằng cách mô tả bằng lời
- **Họ tên:** Nguyễn Tuấn Bách
- **Mã học viên:** 2A202603596
- **Ngày tra nguồn:** 30/11/2026

**Vì sao chọn sản phẩm này.** Viết code là việc model mạnh lên nhanh nhất, nên Lovable là ca thử khó cho câu hỏi của bài. Trong năm 2026, Google và OpenAI đều đã tự làm phần "nói một câu, ra một app có cơ sở dữ liệu". Vậy mà doanh thu quy năm của Lovable vẫn tăng từ 500 triệu USD (6/2026) lên hơn 600 triệu USD (9/2026), theo số công ty tự công bố ([TechCrunch 9/6/2026](https://techcrunch.com/2026/06/09/lovable-says-it-has-hit-500m-in-annualized-revenue-with-1-million-new-projects-a-week/), [TechCrunch 24/9/2026](https://techcrunch.com/2026/09/24/lovables-annualized-revenue-crosses-600m-as-vibe-coding-takes-off/)). Bài này tìm xem phần nào của Lovable đang chịu được sức ép đó.

**Quy ước:** câu nào không có link và là suy luận thì ghi **(giả định)**. Memo dựa trên tài liệu công khai và review, không dựa trên dùng thử.

---

## §1 Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 11/2024 | **Ra mắt Lovable** cho người không biết code | Lập trình bằng AI lúc đó chủ yếu phục vụ lập trình viên **(giả định)**. Lovable ghép model của OpenAI, Google và Anthropic | Đổi nhóm khách từ người biết code sang người có ý tưởng. Tám tháng sau có hơn 2,3 triệu người dùng hoạt động và 180.000 thuê bao trả tiền | [TechCrunch 17/7/2025](https://techcrunch.com/2025/07/17/lovable-becomes-a-unicorn-with-200m-series-a-just-8-months-after-launch/), [TechCrunch 25/2/2025](https://techcrunch.com/2025/02/25/swedens-lovable-an-app-building-ai-platform-rakes-in-16m-after-spectacular-growth/) |
| 24/4/2025 | **Lovable 2.0**: không gian làm việc nhiều người, gói Teams, Security Scan, tên miền riêng | Một tháng trước (21/3/2025), Lovable nhận báo cáo lỗ hổng: 170 app do Lovable tạo để lộ dữ liệu vì thiếu phân quyền ở cơ sở dữ liệu | Đi từ công cụ cho một người sang chỗ làm chung. Bảo mật trở thành một phần của sản phẩm | [Lovable 2.0](https://lovable.dev/blog/lovable-2-0), [Superblocks về lỗ hổng](https://www.superblocks.com/blog/lovable-vulnerabilities) |
| 23/7/2025 | **Agent thành mặc định**, đổi từ "1 tin nhắn = 1 credit" sang tính theo độ phức tạp | Hai tháng trước, Anthropic phát hành chính thức Claude Code cùng Claude 4 (22/5/2025): hãng model tự bán agent lập trình. Lovable vừa gọi 200 triệu USD | Đổi cùng lúc cách làm việc và cách thu tiền. Từ đây sinh ra nỗi lo lớn nhất của người dùng: không biết trước tốn bao nhiêu credit (§2) | [Lovable Agent](https://lovable.dev/blog/agent), [giá cũ, bản beta](https://lovable.dev/blog/agent-mode-beta), [Claude 4](https://www.anthropic.com/news/claude-4) |
| 29/9/2025 | **Lovable Cloud và Lovable AI**: có sẵn cơ sở dữ liệu, đăng nhập, lưu file, gọi model trong app | Trước đó app phải nối Supabase bên ngoài để có backend. Doanh thu định kỳ năm vừa qua 100 triệu USD | Từ nơi *dựng* app thành nơi app *sống*. Dữ liệu của app bắt đầu nằm ở Lovable, và tiền vận hành thành nguồn thu thứ hai | [Lovable Cloud and AI](https://lovable.dev/blog/introducing-lovable-cloud-and-ai) |
| 3/6/2026 | **MCP server cho mọi gói**, kể cả Free; 22/7/2026 thành plugin của Codex | Google AI Studio đã có app full-stack kèm Firebase (18/3/2026). OpenAI mở beta ChatGPT Sites (9/7/2026) | Chấp nhận rằng người dùng có thể *bắt đầu* ở ChatGPT hay Claude, và giữ phần dựng, lưu, chạy ở phía sau | [Changelog, mục Jun 3 và Jul 22](https://docs.lovable.dev/changelog), [Google 18/3/2026](https://blog.google/innovation-and-ai/technology/developers-tools/full-stack-vibe-coding-google-ai-studio/), [Playcode về ChatGPT Sites](https://playcode.io/blog/chatgpt-sites-explained) |
| 8–9/2026 | **Tự hậu huấn luyện model, và dùng dữ liệu gói Free/Pro để huấn luyện** từ 9/9/2026, trừ khi người dùng từ chối | Vừa gọi 400 triệu USD, định giá 13,3 tỷ USD. Hãng model giờ vừa là nhà cung cấp vừa là đối thủ | Lần đầu Lovable biến dữ liệu sử dụng thành tài sản ở lớp model, đổi lại phải trả bằng lòng tin | [Series C, 12/8/2026](https://lovable.dev/blog/series-c), [Model picker is a dead end, 11/8/2026](https://lovable.dev/blog/the-model-picker-is-a-dead-end), [Chính sách dữ liệu](https://docs.lovable.dev/features/business/data-opt-out) |

**Đọc cả chuỗi:** ba nước đi đầu bán *việc dựng app*. Ba nước đi sau bán *việc chạy app* và giảm lệ thuộc vào hãng model. Lovable đang rời khỏi đúng phần mà model làm thay được.

---

## §2 JTBD và bốn lực

**Nhóm người dùng cụ thể:** chủ một dịch vụ nhỏ, không biết code, đang quản lý khách bằng bảng tính. Người thật khớp mô tả này: Leigh (Trustpilot, 5 sao, 22/11/2026) tự nhận không biết gì về làm app, trước đó quản lý "haphazardly" bằng Google Sheets và Word, rồi dựng được hệ thống trong vài giờ ([Trustpilot](https://www.trustpilot.com/review/lovable.dev?page=1)).

**JTBD chính:**

> **Khi** việc quản lý khách đã tràn khỏi mấy file Google Sheets mà tôi không biết code và không đủ tiền thuê người làm, **tôi muốn** tự tả cách mình làm việc rồi có ngay một công cụ chạy thật, có đăng nhập và giữ được dữ liệu, **để** bắt đầu dùng trong tuần này và tự sửa khi cách làm thay đổi.

**Trước đây họ làm bằng cách nào:** Google Sheets và Word (review trên); thuê freelancer hoặc agency; dùng công cụ no-code; mua một SaaS gần đúng nhu cầu, hoặc thôi không làm **(ba cách sau: giả định)**. Với khách lớn, cách cũ là thuê nhiều SaaS rời: Nursa được nêu là đang bỏ 10 hệ thống SaaS ([Series C](https://lovable.dev/blog/series-c)).

| Lực | Nội dung cụ thể | Bằng chứng |
|---|---|---|
| **Đẩy** (cách cũ phiền gì) | Bảng tính không có đăng nhập, không phân quyền theo từng khách, dữ liệu chép tay qua nhiều file. Thuê người thì chậm, và mỗi lần sửa lại phải chờ | Leigh, [Trustpilot](https://www.trustpilot.com/review/lovable.dev?page=1); phần thuê người: giả định |
| **Kéo** (Lovable hút ở đâu) | Vài giờ là có app *chạy được*, không chỉ bản vẽ: kèm cơ sở dữ liệu, đăng nhập, tên miền và thanh toán. Nhiều người nhắm tới kiếm tiền: gần 8/10 người được hỏi đang dựng việc kinh doanh hoặc dự án phụ (khảo sát của chính Lovable) | [Lovable Cloud](https://lovable.dev/blog/introducing-lovable-cloud-and-ai), [Series C](https://lovable.dev/blog/series-c) |
| **Thói quen** (giữ ở cách cũ) | Sheets miễn phí, cả nhóm đã quen, dữ liệu cũ nằm sẵn ở đó. Ô chat ChatGPT cũng mở sẵn mỗi ngày, và giờ tự dựng được site | Sheets: giả định; [ChatGPT Sites](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites) |
| **Nỗi lo** (sợ gì khi đổi) | **(1) Tiền khó đoán:** AI sửa lỗi do chính nó gây ra vẫn trừ credit (1 sao, 29/11/2026). **(2) Khó gặp người hỗ trợ:** khách nói chỉ có bot trả lời mail (1 sao, 24/11/2026); docs ghi AI trả lời trước, và đội hỗ trợ không gỡ lỗi cho từng dự án. **(3) App đang chạy bị dừng:** phải gấp rút chuyển cả site đi nơi khác (1 sao, 13/11/2026); hơn 100 site của khách bị tắt vì trễ thanh toán (3 sao, 17/11/2026). Docs xác nhận: hết credit thì backend tạm dừng, dữ liệu còn nhưng không xem và không xuất ra được cho tới khi chạy lại. **(4) Lộ dữ liệu:** 170 trong 1.645 app được quét để lộ thông tin người dùng (2025) | [Trustpilot tr.1](https://www.trustpilot.com/review/lovable.dev?page=1), [Trustpilot tr.3](https://ca.trustpilot.com/review/lovable.dev?page=3), [chính sách hỗ trợ](https://docs.lovable.dev/introduction/support-policy), [hết credit](https://docs.lovable.dev/introduction/out-of-credits), [Semafor 29/5/2025](https://www.semafor.com/article/05/29/2025/the-hottest-new-vibe-coding-startup-lovable-is-a-sitting-duck-for-hackers) |

**Lực mạnh nhất: lực kéo**, vì khoảng cách giữa "chờ thuê người" và "vài giờ có app chạy được" lớn đến mức người dùng chấp nhận cả bốn nỗi lo. Dấu hiệu: Trustpilot ngày 30/11/2026 có 71% review 5 sao và 16% review 1 sao trên khoảng 2.030 review. Người viết review không đại diện cho toàn bộ người dùng.

**Điều đáng chú ý:** nỗi lo (1) nằm ở lúc *dựng*, còn (2), (3), (4) đều nằm ở lúc *chạy*. Model mạnh lên sẽ tự giảm nỗi lo (1), nhưng không tự giải quyết ba nỗi lo còn lại. Lực kéo là thứ hãng model chép được; chỗ Lovable có thể giữ người lại là phần chạy.

---

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng |
|---|---|---|
| **1. Model nền** | Phần lớn đi thuê, một phần tự hậu huấn luyện | Dùng nhiều model, giao từng phần việc cho model hợp nhất; khởi đầu tự huấn luyện model cho định tuyến, tóm tắt, viết commit message, nay nói các model hậu huấn luyện đã gánh "a meaningful share" việc dựng app, không cho biết tỷ lệ ([Lovable 11/8/2026](https://lovable.dev/blog/the-model-picker-is-a-dead-end)). Công ty hậu huấn luyện trên model nguồn mở, không nói có model nền tự làm từ đầu ([Series C](https://lovable.dev/blog/series-c)) |
| **2. Giao diện và prompt** | Có | Chat, xem trước, Visual Edits ([2.0](https://lovable.dev/blog/lovable-2-0)); Instructions ba tầng: workspace, dự án, cá nhân, mỗi tầng tối đa 10.000 ký tự ([docs](https://docs.lovable.dev/features/knowledge)) |
| **3a. Quy trình dựng** (agent lập kế hoạch, viết, sửa lỗi) | Có | Agent sửa nhiều file, tìm web, tạo ảnh; công ty nói giảm 91% lỗi ([Lovable Agent](https://lovable.dev/blog/agent)) |
| **3b. Quy trình nhóm và quản trị** | Có, mạnh dần ở gói doanh nghiệp | Không gian nhiều người ([2.0](https://lovable.dev/blog/lovable-2-0)); workspace có thể chặn publish khi còn lỗi bảo mật nghiêm trọng, kể cả publish từ Slack, API hay MCP ([changelog, Nov 18 2026](https://docs.lovable.dev/changelog)). Mọi gói đều có, nhưng mặc định tắt, trừ workspace Enterprise mới ([docs](https://docs.lovable.dev/features/privacy-and-security-settings)) |
| **4. Tích hợp vào việc hằng ngày** | Có, nhưng là ống nối ra ngoài | GitHub đồng bộ hai chiều ([docs](https://docs.lovable.dev/integrations/github)); Slack, nhiều connector ([changelog](https://docs.lovable.dev/changelog)); điều khiển được từ ChatGPT, Claude, Cursor ([MCP](https://docs.lovable.dev/integrations/lovable-mcp-server)). Lovable chưa phải nơi đa số khách mở đầu ngày như email hay lịch **(giả định)** |
| **5. Dữ liệu riêng của khách và app đang chạy** | Có, mạnh | Cơ sở dữ liệu, tài khoản người dùng cuối, file nằm trong backend có sẵn ([docs](https://docs.lovable.dev/integrations/cloud)); thanh toán trong app ([changelog, Apr 24 2026](https://docs.lovable.dev/changelog)); hơn 900 triệu lượt ghé app mỗi tháng ([Series C](https://lovable.dev/blog/series-c)) |
| **6. Cách đánh giá chất lượng** | Một phần | *Với model:* thử trên prompt, công cụ và agent loop của Lovable, mỗi bài chạy nhiều lần, so người chấm với LLM chấm ([Lovable](https://lovable.dev/blog/the-model-picker-is-a-dead-end)). *Với app của khách:* có quét bảo mật, nhưng docs nói rõ không bảo đảm an toàn và khách tự chịu trách nhiệm ([docs](https://docs.lovable.dev/features/security)). Chưa thấy nguồn nào nói có chuyên gia từng ngành chấm app của khách |
| **7. Kênh và lòng tin** | Kênh mạnh, lòng tin còn nứt | Kênh: cộng đồng hơn 100.000 người ([One year](https://lovable.dev/blog/one-year-of-lovable)), *có người* ở gần 2/3 công ty Fortune 500 dùng, không phải 2/3 công ty mua ([TechCrunch](https://techcrunch.com/2026/09/24/lovables-annualized-revenue-crosses-600m-as-vibe-coding-takes-off/)). Nứt: lỗi lộ dữ liệu bị báo từ 3/2025; báo cáo cuối 5/2025 nói vẫn chưa sửa, và người viết báo cáo làm ở Replit, một đối thủ ([Semafor](https://www.semafor.com/article/05/29/2025/the-hottest-new-vibe-coding-startup-lovable-is-a-sitting-duck-for-hackers)); trang Trust Center ra ngày 7/8/2026, mười ngày sau chuyển sang tắt mặc định ([changelog, Aug 7 và Aug 17](https://docs.lovable.dev/changelog)) |
| **8. Phụ thuộc model** | Thấp với một hãng, cao với cả nhóm | Dùng model của Anthropic, OpenAI, Google trong cùng sản phẩm, đổi được ([docs](https://docs.lovable.dev/integrations/ai)). Đổi giữa chừng có thể mất ngữ cảnh đã lưu đệm, nên phải đáng giá mới đổi ([Lovable](https://lovable.dev/blog/the-model-picker-is-a-dead-end)). Nhưng OpenAI và Google giờ cũng là đối thủ |

**Nối với §2:** lớp 3a và 5 giúp làm JTBD tốt nhất ("có ngay công cụ chạy thật, giữ được dữ liệu"). **Lớp 5 giữ người mạnh nhất.** Cũng chính nó tạo ra nỗi lo (2), (3), (4): app càng sống ở Lovable thì sự cố càng đau.

### Bậc 2 · Thử "model ngày mai"

| Lớp | Nếu model nền ngày mai tự làm được tính năng chính | Nhãn |
|---|---|---|
| **1. Model nền, định tuyến** | Một model đủ giỏi và đủ rẻ thì không cần chia việc cho nhiều model. Model hậu huấn luyện giúp rẻ hơn và bớt lệ thuộc, nhưng việc nó làm vẫn là dựng app, nên model nền mạnh lên sẽ thu hẹp lợi thế **(giả định)** | **Bù model yếu** |
| **2. Giao diện và prompt** | Model hiểu ý tốt hơn thì prompt hệ thống và chỉnh tay bớt giá trị; chat kèm xem trước giờ ô chat nào cũng có | **Bù model yếu** |
| **3a. Quy trình dựng** | Đây chính là việc model làm được. Con số giảm 91% lỗi là thước đo cho phần model từng yếu | **Bù model yếu** |
| **3b. Quy trình nhóm, quản trị** | Model giỏi không tự biết ai trong công ty được publish, dữ liệu nào cấm ra ngoài. App càng dễ dựng thì càng cần chỗ quản | **Bền** |
| **4. Tích hợp** | Vẫn cần khoá truy cập và sự đồng ý của khách để vào Slack, GitHub. Nhưng model giỏi cũng tự viết phần nối, và MCP làm chuẩn nối thành của chung | **Bền, nhưng yếu** |
| **5. Dữ liệu và app đang chạy** | Model viết lại được code, không viết ra được bản ghi khách hàng, mật khẩu người dùng, tên miền đã in trên danh thiếp, lịch sử thanh toán | **Bền** |
| **6a. Quét lỗi app của khách** | Model tự soát được lỗi code. Phần model không làm thay được là *đứng ra chịu* khi app lộ dữ liệu, nhưng Lovable **chưa nhận** phần này | **Bù model yếu** |
| **6b. Bộ tiêu chí chấm model** | Biết bản dựng nào là tốt với người không biết code là hiểu biết ngoài model. Nhưng nó chỉ giúp Lovable *chọn* model; khi các model đều đủ giỏi thì chọn đúng bớt quan trọng | **Bền, nhưng yếu** |
| **7. Kênh, lòng tin** | Cộng đồng và thương hiệu không mất đi khi model giỏi hơn, dù lòng tin có thể mất vì một sự cố | **Bền, nhưng dễ vỡ** |
| **8. Phụ thuộc model** | Không phải lớp giá trị mà là mức rủi ro. Dễ đổi model giúp *sống sót* trước một nhà cung cấp, nhưng đối thủ cũng dễ đổi như vậy | Không gắn nhãn |

**Đếm lại:** bốn lớp bù model yếu (1, 2, 3a, 6a) và năm lớp bền (3b, 4, 5, 6b, 7). Trong năm lớp bền, 4 và 6b yếu, 7 dễ vỡ. Chỉ 3b và 5 là bền rõ, nên Bậc 3 thử kỹ hai lớp này.

### Bậc 3 · Thử "chép trong 6 tháng"

Ước lượng thời gian trong bảng là **giả định**.

| Lớp bền | Muốn chép cần gì | Hãng model đã vào chưa? | Kết luận |
|---|---|---|---|
| **3b. Nhóm, quản trị** | Phân quyền, duyệt publish, nhật ký, hợp đồng doanh nghiệp | **Rồi.** ChatGPT Sites có ở gói Business và Enterprise; quản trị viên phân quyền theo vai trò ai được tạo và publish Sites ([OpenAI](https://help.openai.com/en/articles/20001338-managing-chatgpt-sites-for-your-workspace)) | Tính năng chép được trong khoảng 6 tháng. OpenAI còn có sẵn hợp đồng ChatGPT Enterprise |
| **4. Tích hợp** | Kỹ sư và đăng ký app với từng bên | **Rồi.** Ở workspace được hỗ trợ, ChatGPT Sites dùng được app mà mỗi người truy cập đã nối với ChatGPT ([OpenAI](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites)); Google AI Studio gắn sẵn [Firebase và kho giữ API key](https://blog.google/innovation-and-ai/technology/developers-tools/full-stack-vibe-coding-google-ai-studio/) | Chép được trong vài tháng. Đứng một mình thì không giữ được ai |
| **6b. Bộ tiêu chí chấm model** | Nhiều lượt dựng app thật của người không biết code, và người chấm | Chưa thấy nguồn về bộ tiêu chí cho riêng nhóm người dùng này. Nhưng OpenAI và Google giờ có lượt dựng app thật của chính họ **(giả định)** | Phải mất thời gian gom dữ liệu, nhưng hãng model có sẵn lượng người dùng để gom |
| **5a. Hạ tầng chạy app** | Hosting, cơ sở dữ liệu, đăng nhập | **Rồi.** ChatGPT Sites cho mỗi site cơ sở dữ liệu tới 10 GB, đăng nhập riêng, tên miền riêng ở nơi có hỗ trợ ([OpenAI](https://help.openai.com/en/articles/20001339-creating-and-using-chatgpt-sites)) | **Đã bị chép.** Chênh lệch còn lại: theo cùng trang, người dùng Sites tự nối và tự lo bên xử lý thanh toán, và chưa có cách dựng sẵn để sao lưu bản ghi kèm file rồi khôi phục sang site mới; Lovable đã có [thanh toán](https://docs.lovable.dev/changelog) và [sao lưu cơ sở dữ liệu hằng ngày](https://docs.lovable.dev/features/database-backups). Tôi ước lượng chênh lệch này cũng chép được trong khoảng 6 tháng |
| **5b. App và dữ liệu *đã* chạy** | Từng khách chịu chuyển đi. Không mua được bằng tiền | Không hãng nào chép được dữ liệu cũ, chỉ giành được app *mới* | **Khó chép nhất, nhưng không khoá chặt.** Code lấy ra được qua GitHub hoặc zip, dữ liệu và mật khẩu đã băm xuất được. Phần phải làm tay: đăng nhập bên ngoài, file, khoá bí mật, việc chạy định kỳ, connector và các lệnh gọi AI ([bảng "What migrates"](https://docs.lovable.dev/tips-tricks/external-deployment-hosting)). Với người không biết code, đó là rào thật |
| **7. Kênh, lòng tin** | Thời gian và không gây sự cố | ChatGPT có kênh lớn hơn nhiều **(giả định)**. Ngược lại, Lovable đang *vay* kênh đó qua MCP và plugin Codex | Cộng đồng khó chép; kênh qua ChatGPT thì có thể bị siết bất cứ lúc nào |

**Các lớp có ghép khớp không? Có một cặp đã khớp, một chuỗi chưa khớp.**

- **Đã khớp: 5 × 4.** Connector và AI trong app chạy *qua* Lovable chừng nào app còn dùng backend có sẵn. Rời backend là phải chuyển dữ liệu *và* thay connector, lệnh gọi AI, nên khó hơn chuyển từng thứ.
- **Đang ghép: 5 × 3b.** Chặn publish khi có lỗi nghiêm trọng chỉ có tác dụng vì Lovable giữ cả nút publish lẫn nơi app chạy. Nhưng luật này mặc định tắt ở hầu hết workspace, nên mối ghép chưa tới phần đông khách.
- **Chưa khớp: 5 × 6 × 7.** Giữ app của khách, nhưng chưa chịu trách nhiệm về độ an toàn và có khách kêu không gặp được người hỗ trợ. Thứ giữ khách (lớp 5) đang làm hao lòng tin (lớp 7) thay vì nuôi nó.
- **Vòng dữ liệu → model chưa chắc.** Từ 9/9/2026 chỉ dữ liệu *dựng app* của gói Free/Pro được dùng để huấn luyện. Dữ liệu người dùng cuối bị loại trừ, dữ liệu Business/Enterprise mặc định bị loại trừ ([docs](https://docs.lovable.dev/features/business/data-opt-out)). Vòng này giúp dựng app tốt hơn, tức là đầu tư vào lớp bù model yếu.

### Bậc 4 · Kết luận

**Độ dày: VỪA.** Không *mỏng*, vì lớp 5b sống được khi model mạnh lên và đã ghép với lớp 4. Chưa *dày*, vì hạ tầng (5a) và quản trị (3b) đã có hãng model làm, chưa có chuyên môn ngành trong cách đánh giá, và chuỗi dữ liệu, chất lượng, lòng tin còn đứt.

> **Lớp bọc của Lovable vừa, vì phần dựng app thì model làm được, hạ tầng thì OpenAI và Google đã chép, nhưng app đang chạy cùng dữ liệu, connector và lệnh gọi AI của khách ghép với nhau nên người không biết code khó chuyển đi. Kết luận này sai nếu đến hết 11/2027 một hãng model cho người không biết code tự chuyển trọn một app Lovable đang chạy sang chỗ họ (khi đó lớp bọc mỏng hơn), hoặc Lovable nhận trách nhiệm bảo mật bằng hợp đồng và có số cho thấy đa số app trả tiền vẫn chạy sau 12 tháng (khi đó lớp bọc dày hơn).**

**Điểm yếu nhất trong lập luận:** lớp 5b chỉ có giá trị nếu app *thật sự được dùng lâu*. Tôi không tìm thấy số giữ chân theo app; TechCrunch cũng nêu nghi vấn về dự án bị bỏ ([9/6/2026](https://techcrunch.com/2026/06/09/lovable-says-it-has-hit-500m-in-annualized-revenue-with-1-million-new-projects-a-week/)). Con số 60 triệu dự án không trả lời câu này.

---

## §4 Dự đoán (đến hết 11/2027)

### Dự đoán 1 (chính): Lovable bán riêng phần "giữ app sống"

- **Dự đoán:** Lovable ra gói hoặc phần mua thêm *dưới mức Enterprise* cho app đang chạy, có ít nhất một trong ba thứ hiện chưa thấy trong docs của các gói này: thời gian chờ trước khi backend bị dừng vì hết credit, cam kết thời gian hoạt động, hoặc người hỗ trợ xử lý sự cố của từng app.
- **Dựa trên lớp nào:** đầu tư thêm vào **lớp 5** và nối nó với **lớp 7**, đúng chỗ ghép đang đứt ở Bậc 3.
- **Lập luận:**
  - Nước đi 29/9/2025 (Cloud) đưa app về sống ở Lovable. Ngày 18/6/2026 công ty gộp tiền dựng, chạy và AI vào một số dư credit ([changelog, Jun 18](https://docs.lovable.dev/changelog)). Hệ quả là hết credit thì backend của app đang có khách cũng dừng ([docs](https://docs.lovable.dev/introduction/out-of-credits)).
  - Nỗi lo (2) và (3) ở §2 đều thuộc lúc chạy, nên agent dựng app giỏi hơn không chữa được.
  - Công ty đã tách dần phần chạy: có sao lưu hằng ngày, cảnh báo sắp hết credit tính riêng theo tiền chạy app, và nút liên hệ hỗ trợ ngay trong dự án cho Enterprise ([changelog, Aug 24 2026](https://docs.lovable.dev/changelog)). Bước tiếp theo hợp lý là bán sự yên tâm cho gói thấp hơn.
- **Sai nếu:** đến hết 11/2027, ở gói Pro và Business, hết credit vẫn dừng backend ngay, không có cam kết vận hành, và đội hỗ trợ vẫn không xử lý từng app.

### Dự đoán 2: phần dựng app bị ép giá, Lovable giảm hoặc miễn tiền cho việc sửa lỗi

- **Dự đoán:** ở gói Pro, Lovable miễn hoặc tự động hoàn credit cho việc sửa lỗi do agent gây ra.
- **Dựa trên lớp nào:** bớt thu ở **lớp 3a** (bù model yếu), chuyển sang thu ở lớp 5.
- **Lập luận:** nước đi 23/7/2025 tạo ra giá theo độ phức tạp và nỗi lo (1). Công ty đã lùi một bước khi cho trò chuyện miễn phí trong hạn mức ngày ([changelog, Sep 21 2026](https://docs.lovable.dev/changelog)), tặng 10 lần sửa lỗi bảo mật ([docs](https://docs.lovable.dev/features/security)) và hỏi lại khi một tin nhắn tốn tới 20 credit ([docs](https://docs.lovable.dev/introduction/credits-and-usage)). ChatGPT Sites thì không bán gói riêng mà nằm trong gói ChatGPT trả phí ([Playcode](https://playcode.io/blog/chatgpt-sites-explained)), nên thu tiền cho lỗi của chính AI sẽ ngày càng khó giữ.
- **Sai nếu:** đến hết 11/2027 sửa lỗi của agent vẫn trừ credit như cũ.

---

## §5 AI log

**Công cụ:** Claude Code (model Claude Opus 5.5), có tìm web và đọc trang qua subagent.

**Khai thẳng về mức độ:** AI làm phần lớn bài: tra nguồn, đề xuất sản phẩm và viết bản nháp đầy đủ của cả §1–§5, kể cả nhãn và kết luận. Các bước kiểm trong bảng dưới đây cũng do AI chạy theo yêu cầu. Việc của tôi ghi ở cuối phần này.

### Việc AI làm và cách kiểm lại

| Việc | Ai làm | Đã kiểm lại thế nào |
|---|---|---|
| Chọn Lovable | AI đề xuất | Kiểm đủ 3 điều của Bước 0: AI là lõi, hơn 3 nước đi có nguồn, có review thật |
| Research: mốc thời gian, vốn, doanh thu (§1) | AI | Mở blog Lovable, TechCrunch, Wikipedia; chỗ nào lệch nhau thì ưu tiên báo gốc. Ngày trong changelog kiểm lần hai bằng cách tải file gốc và đối chiếu tiêu đề ngày |
| Research: review người dùng (§2) | AI | Đọc trên Trustpilot và AWS Marketplace; không dùng review chỉ thấy ở kết quả tìm kiếm. Nỗi lo "app bị dừng" và "khó gặp người hỗ trợ" đối chiếu thêm với docs của Lovable |
| Research: từng lớp sản phẩm (§3) | AI | Đọc docs về backend, model, GitHub, MCP, bảo mật, chuyển dữ liệu, chính sách huấn luyện; kiểm lại lần hai với trang gốc |
| Research: hãng model đã vào mảng này chưa (§3) | AI | Đọc bài chính thức của Google và trang trợ giúp của OpenAI; tin rò rỉ về Anthropic không dùng |
| Research: lỗ hổng bảo mật (§1–§3) | AI | Đọc Semafor và Superblocks; ghi rõ người viết báo cáo làm ở đối thủ |
| Research: thứ Lovable đã có, để dự đoán không trùng (§4) | AI | Đọc docs về credit, hỗ trợ, sao lưu; viết lại hai dự đoán |
| Viết JTBD, bốn lực | AI viết nháp | Câu nào không có nguồn thì ghi "giả định" |
| Bóc lớp, gắn nhãn, độ dày, câu "sai nếu" (§3) | AI viết nháp | Hỏi câu "model ngày mai" cho từng lớp. Tôi yêu cầu kiểm lại lần hai: AI đối chiếu §3 với trang gốc và sửa các điểm ở mục 9 bên dưới |
| Dự đoán (§4) | AI viết nháp | Mỗi dự đoán trỏ về lớp, nước đi, lực, và có "sai nếu" |
| Kiểm link | AI | Mở lại toàn bộ link bằng lệnh tự động: chỉ 4 link TechCrunch và 2 link Trustpilot chặn lệnh này (403), nhưng đã đọc được bằng công cụ đọc trang |

### Lỗi AI mắc phải và đã loại

1. **Sai ngày do đọc lệch tiêu đề.** Mục chặn publish vì lỗi bảo mật được báo là 17/11 rồi 26/11/2026; file gốc cho thấy **18/11**. Plugin Codex được báo là 21/7; file gốc là **22/7**.
2. **Bỏ sót đối thủ lớn nhất.** Lần tìm đầu báo không có hãng model nào ra công cụ dựng app. Tìm lại thì có Google AI Studio (3/2026) và ChatGPT Sites (7/2026).
3. **Tin rò rỉ không dùng làm bằng chứng.** Tin Anthropic thử công cụ dựng app (4/2026) chưa có xác nhận chính thức, nên không đưa vào §3.
4. **Nguồn mâu thuẫn.** Wikipedia ghi Series A là 2/2025, còn TechCrunch là 17/7/2025: dùng TechCrunch. Một blog ghi doanh thu 200 triệu USD vào 4/2026 là số cũ: bỏ.
5. **Nhầm tên miền.** Có trang Trustpilot của lovable.ai, không phải lovable.dev: bỏ.
6. **Không đọc được thì không dùng.** G2 và TheNextWeb chặn (403), trang NVD trả về rỗng. Vì vậy sự cố bảo mật 4/2026 mà kết quả tìm kiếm nhắc tới không được đưa vào bài.
7. **Dự đoán trùng thứ đã có.** Nháp đầu đoán Lovable sẽ thêm khôi phục dữ liệu và xem trước chi phí. Đọc docs thì đã có sao lưu hằng ngày và mốc hỏi lại 20 credit, nên viết lại cả hai dự đoán.
8. **Nguồn có lợi ích riêng.** Số doanh thu, khảo sát, "giảm 91% lỗi" là Lovable tự công bố. Superblocks và Playcode là bên cạnh tranh. Ngày 9/7/2026 của ChatGPT Sites lấy từ Playcode; bản tóm tắt ghi chú phát hành của OpenAI cũng ghi ngày này, nhưng tôi chưa thấy nguyên văn mục đó.
9. **Sửa khi kiểm lại §3 lần hai.** (a) Nháp nói model hậu huấn luyện "lo phần hẹp", trái với chính nguồn. (b) Nháp nói công cụ quản trị chủ yếu ở gói doanh nghiệp, trong khi chặn publish có ở mọi gói nhưng mặc định tắt. (c) Chưa ghi báo cáo lỗ hổng do người của đối thủ Replit viết. (d) Lớp 6 gộp hai thứ khác nhau, nên tách thành 6a và 6b, và đổi nhãn 6b. (e) Vế "sai nếu" quá dài, hai điều kiện phải xảy ra cùng lúc mới tính là sai, nên viết gọn lại cho dễ kiểm.

### Việc của tôi

- Tạo repo, đưa đề bài và giao AI làm
- Quyết định dùng bản nháp của AI, gồm sản phẩm Lovable do AI đề xuất
- Yêu cầu AI kiểm lại §3 lần hai
- Quyết định AI log chỉ ghi những việc đã thật sự làm
