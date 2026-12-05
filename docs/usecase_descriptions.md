# Mô tả chi tiết các Use Case (13 Module)

Tài liệu này tổng hợp mô tả chức năng, tác nhân, quan hệ (`<<include>>`, `<<extend>>`, `Generalization`), tiền điều kiện và hậu điều kiện của **13 Use Case chính** (tương ứng 1–13 với `state_diagram_descriptions.md`) cùng **Phụ lục 2 Use Case quản lý mật khẩu** để phục vụ viết Chương 2 báo cáo đồ án **Kallo**.

## Bảng tổng hợp 13 Use Case chính

| STT | Tên Use Case | Tác nhân | Chức năng chính |
| :---: | :--- | :--- | :--- |
| 1 | **Manage Health Profile** *(Quản lý hồ sơ sức khỏe)* | User | Khởi tạo và cập nhật chỉ số cơ thể, mục tiêu cân nặng, dị ứng, bệnh lý nền, tính toán và xem BMI/BMR/TDEE/calo mục tiêu. |
| 2 | **Log Meals** *(Ghi nhật ký bữa ăn)* | User | Xem nhật ký ăn uống theo ngày, chọn buổi ăn, thêm món qua tìm kiếm/ảnh AI/mã vạch/món tùy chỉnh, sửa/xóa bản ghi và cập nhật tổng hợp dinh dưỡng ngày. |
| 3 | **Manage Custom Foods** *(Quản lý món ăn tùy chỉnh)* | User | Xem danh sách món cá nhân, tạo mới món tùy chỉnh hoặc công thức từ nguyên liệu, chỉnh sửa và xóa mềm món cá nhân. |
| 4 | **View Personalized Meal Plan Suggestions** *(Xem gợi ý thực đơn cá nhân hóa)* | User | Sinh và xem thực đơn 1–7 ngày cá nhân hóa theo calo, dị ứng, bệnh lý nền, ngân sách và áp dụng thực đơn vào nhật ký bữa ăn. |
| 5 | **Chat with Nutrition Chatbot** *(Trò chuyện với Chatbot dinh dưỡng)* | User | Tạo cuộc hội thoại mới, gửi câu hỏi và nhận tư vấn dinh dưỡng cá nhân hóa từ AI, xem lịch sử hội thoại và xóa hội thoại. |
| 6 | **View Dashboard Overview** *(Xem tổng quan Dashboard)* | User | Xem tổng quan calo nạp/tiêu hao, tỷ lệ đa lượng (Protein, Carbs, Fat), tiến độ cân nặng và lọc số liệu theo ngày/tuần/tháng. |
| 7 | **Manage Friends** *(Quản lý bạn bè)* | User | Xem danh sách bạn bè, tìm kiếm người dùng theo tên hoặc mã kết bạn, gửi lời mời, chấp nhận/từ chối lời mời và hủy kết bạn. |
| 8 | **Manage Users** *(Quản lý người dùng)* | Admin | Xem danh sách tài khoản phân trang, tìm kiếm/lọc, xem chi tiết tài khoản & phiên đăng nhập, khóa/mở khóa tài khoản, thu hồi phiên và phân quyền vai trò. |
| 9 | **Manage Foods** *(Quản lý món ăn)* | Admin | Thêm món ăn chuẩn hệ thống, cập nhật thông tin dinh dưỡng/ảnh, ẩn (xóa mềm) món ăn và duyệt/từ chối món ăn do người dùng đóng góp. |
| 10 | **Manage Ingredients** *(Quản lý nguyên liệu)* | Admin | Thêm nguyên liệu chuẩn, cập nhật thông tin dinh dưỡng trên 100g, vô hiệu hóa nguyên liệu và gắn/gỡ cờ dị ứng (`is_allergen`). |
| 11 | **Manage Badges** *(Quản lý huy hiệu)* | Admin | Xem danh sách huy hiệu, tạo huy hiệu mới kèm điều kiện và điểm thưởng, cập nhật cấu hình và kích hoạt/vô hiệu hóa huy hiệu. |
| 12 | **Manage Challenges** *(Quản lý thử thách)* | Admin | Xem danh sách thử thách, tạo thử thách mới, chỉnh sửa thông tin thử thách và kích hoạt/vô hiệu hóa thử thách. |
| 13 | **Manage Notifications** *(Quản lý thông báo)* | Admin | Tạo thông báo hệ thống, lên lịch gửi thông báo và theo dõi lịch sử gửi thông báo. |

---

## 1. Manage Health Profile (Quản lý hồ sơ sức khỏe)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng đã đăng nhập thiết lập hồ sơ sức khỏe ban đầu (trong quá trình onboarding) và quản lý toàn bộ thông tin thể trạng cá nhân về sau. Use Case bao gồm việc cập nhật các chỉ số cơ thể, thiết lập mục tiêu cân nặng, khai báo dị ứng thực phẩm và bệnh lý nền, xem các chỉ số trao đổi chất đã tính toán (`BMI`, `BMR`, `TDEE`, mục tiêu calo/macro, lượng nước), cũng như tính toán lại mục tiêu khi cân nặng ghi nhận mới thay đổi.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Health Profile` bao hàm `Login`; các Use Case con `Create Health Profile`, `Update Body Metrics`, `Set Weight Goal`, `View BMI, TDEE, Daily Calorie Target`, và `Recalculate Health Targets` bao hàm `Calculate BMI, TDEE, Calorie Target`.
  * **`<<extend>>`:** `Create Health Profile`, `Update Body Metrics`, `Set Weight Goal`, `Manage Allergies`, `Manage Chronic Conditions`, `View BMI, TDEE, Daily Calorie Target`, và `Recalculate Health Targets` mở rộng cho `Manage Health Profile`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **Create Health Profile:** Cho phép người dùng khởi tạo hồ sơ lần đầu qua wizard (`PUT /api/v1/users/me/profile`), lưu bản ghi mới vào `user_health_profiles`.
  * **Update Body Metrics:** Cho phép chỉnh sửa giới tính (`gender`), ngày sinh (`dob`), chiều cao (`heightCm`: 50–250 cm), cân nặng (`weightKg`: 20–300 kg), mức độ vận động (`activityLevel`) và mục tiêu bước chân (`stepGoal`: 1.000–100.000).
  * **Set Weight Goal:** Cho phép chọn loại mục tiêu (`LOSE_WEIGHT`, `MAINTAIN_WEIGHT`, `GAIN_WEIGHT`), cân nặng mục tiêu (`targetWeightKg`) và tốc độ thay đổi mỗi tuần (`weeklyRateKg`: 0,00–1,50 kg/tuần), có kiểm tra ràng buộc an toàn (người dưới 18 tuổi chỉ được giữ cân, kiểm tra ngưỡng BMI tối thiểu 18,5 / tối đa 35,0, sàn calo tối thiểu 1500 kcal cho nam và 1200 kcal cho nữ).
  * **Manage Allergies:** Cho phép xem và cập nhật danh sách nguyên liệu gây dị ứng của cá nhân (`GET/PUT /api/v1/users/me/allergies`) lưu vào bảng `user_allergies`, kiểm tra hợp lệ qua `IngredientLookup`.
  * **Manage Chronic Conditions:** Cho phép xem danh mục bệnh lý nền hệ thống (`GET /api/v1/chronic-conditions`) và cập nhật danh sách bệnh lý nền đang mắc (`GET/PUT /api/v1/users/me/chronic-conditions`) lưu vào `user_chronic_conditions`.
  * **View BMI, TDEE, Daily Calorie Target:** Hiển thị kết quả `BMI`, `BMR`, `TDEE`, `dailyCalorieGoal`, phân bổ đa lượng (`proteinGrams`, `carbGrams`, `fatGrams`) và mục tiêu nước uống (`waterLiters`).
  * **Recalculate Health Targets:** Cho phép người dùng áp dụng đề xuất tính lại TDEE và calo mục tiêu dựa trên cân nặng mới nhất (`POST /api/v1/users/me/profile/recalculate`), tự động chuyển sang `MAINTAIN_WEIGHT` nếu đã đạt mục tiêu (`TARGET_REACHED`).
  * **Calculate BMI, TDEE, Calorie Target (`<<include>>`):** Tính tuổi, BMI, BMR (công thức Mifflin–St Jeor), TDEE (`BMR * PAL`), calo mục tiêu ngày, macro (Protein 2,0 g/kg, Fat 25% calo, Carbs phần còn lại) và lượng nước (`0,035 * weightKg`).
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`) với JWT Access Token hợp lệ và `email_verified = true`. Các thao tác cập nhật/xem/dị ứng/bệnh lý/tính lại yêu cầu đã có `UserHealthProfile` (nếu chưa có trả `PROFILE_NOT_FOUND`).
  * *Hậu điều kiện:* Dữ liệu được lưu vào `user_health_profiles`, `user_allergies`, `user_chronic_conditions` và phát sự kiện `ProfileUpdatedEvent`; nếu vi phạm quy tắc an toàn hoặc dữ liệu sai thì rollback và trả mã lỗi chuẩn (`VALIDATION_ERROR`, `UNDERAGE_GOAL_RESTRICTION`, `UNSAFE_TARGET_BMI`, `INVALID_WEEKLY_RATE`, `INVALID_INGREDIENT`).

---

## 2. Log Meals (Ghi nhật ký bữa ăn)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng theo dõi chế độ ăn uống hằng ngày thông qua việc xem nhật ký bữa ăn theo ngày, chọn khung bữa ăn, thêm món ăn từ nhiều nguồn (tìm kiếm văn bản, nhận diện ảnh bằng AI, quét mã vạch, món tự tạo), chỉnh sửa khẩu phần hoặc chuyển buổi ăn, xóa bản ghi log và tự động cập nhật bảng tổng hợp dinh dưỡng trong ngày.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Log Meals` bao hàm `Login` và `Update Daily Nutrition Summary`; `Add Food to Meal` bao hàm `Select Meal Type` và `Search Food`.
  * **`<<extend>>`:** `View Daily Meal Log`, `Add Food to Meal`, `Edit Meal Entry`, và `Delete Meal Entry` mở rộng cho `Log Meals`; `Recognize Food from Photo`, `Scan Food Barcode`, và `Add Custom Food` mở rộng cho `Add Food to Meal`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **View Daily Meal Log:** Tải danh sách nhật ký ăn uống theo ngày (`GET /api/food-logs?date=`), nhóm theo 4 buổi ăn kèm tổng calo/macro và cảnh báo dị ứng nếu món chứa nguyên liệu người dùng dị ứng (`AllergicIngredientWarning`).
  * **Select Meal Type (`<<include>>`):** Chọn khung bữa ăn (`BREAKFAST`, `LUNCH`, `DINNER`, `SNACK`) khi thêm món.
  * **Add Food to Meal:** Tạo bản ghi nhật ký ăn uống idempotent theo `clientUuid` (`POST /api/food-logs`), lưu snapshot dinh dưỡng (`calories`, `proteinG`, `carbsG`, `fatG`, `sugarG`, `fiberG`) tại thời điểm ghi vào `user_food_logs` kèm nguồn (`LogSource`) và chặn ghi nhận ngày tương lai.
  * **Search Food (`<<include>>`):** Tìm kiếm món ăn trong danh mục hệ thống, Open Food Facts và món tùy chỉnh của chính người dùng (`GET /api/foods/search`) hỗ trợ tiếng Việt không dấu.
  * **Recognize Food from Photo (`<<extend>>`):** Tải ảnh bữa ăn lên (`POST /api/food-logs/recognize`), gọi AI Service nhận diện món Việt Nam theo ngưỡng độ tin cậy, kiểm tra rate limit (`NutriRateLimiter`) và cảnh báo dị ứng trước khi lưu log (`LogSource.AI_PHOTO`), đồng thời chuyển ảnh tạm sang lưu trữ chính thức trên MinIO.
  * **Scan Food Barcode (`<<extend>>`):** Tra cứu sản phẩm đóng gói theo mã vạch (`GET /api/foods/barcode/{code}`) trong CSDL nội bộ và Open Food Facts để thêm vào bữa ăn (`LogSource.BARCODE`).
  * **Add Custom Food (`<<extend>>`):** Tạo nhanh món ăn cá nhân ngay trong luồng thêm món khi không tìm thấy món phù hợp rồi ghi nhận vào nhật ký (`LogSource.CUSTOM`).
  * **Edit Meal Entry:** Cập nhật khẩu phần (`servingGrams` / `servingQuantity`) hoặc đổi buổi ăn của bản ghi đã ghi (`PUT /api/food-logs/{id}`).
  * **Delete Meal Entry:** Xóa mềm bản ghi nhật ký (`DELETE /api/food-logs/{id}`, đặt `deleted_at = now()`).
  * **Update Daily Nutrition Summary (`<<include>>`):** Gọi `DailySummaryService.recalculate(userId, loggedDate)` để tổng hợp lại calo, Protein, Carbs, Fat, đường, chất xơ trong `daily_summaries` và phát sự kiện `MealLoggedEvent`.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`). Các chức năng chụp ảnh/quét mã yêu cầu quyền camera/thư viện ảnh và dịch vụ AI/MinIO hoạt động.
  * *Hậu điều kiện:* Bản ghi `user_food_logs` và bảng `daily_summaries` được cập nhật đồng bộ; nếu lỗi thì rollback giao dịch, dọn ảnh tạm trên MinIO và trả mã lỗi (`VALIDATION_ERROR`, `FOOD_NOT_FOUND`, `FOOD_LOG_NOT_FOUND`, `FUTURE_DATE_NOT_ALLOWED`, `UNSUPPORTED_IMAGE_TYPE`, `NON_FOOD_DETECTED`, `TOO_MANY_REQUESTS`).

---

## 3. Manage Custom Foods (Quản lý món ăn tùy chỉnh)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng tự quản lý kho món ăn cá nhân (`source = USER_CUSTOM`, gắn `owner_user_id = currentUserId`) phục vụ các món ăn tự nấu hoặc sản phẩm chưa có trong hệ thống, bảo đảm tính riêng tư và không làm ảnh hưởng dữ liệu nhật ký cũ khi chỉnh sửa hoặc xóa.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Custom Foods` bao hàm `Login`.
  * **`<<extend>>`:** `View Custom Food List`, `Create Custom Food`, `Edit Custom Food`, và `Delete Custom Food` mở rộng cho `Manage Custom Foods`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **View Custom Food List:** Hiển thị danh sách món ăn tùy chỉnh thuộc quyền sở hữu của người dùng (lọc từ tìm kiếm `GET /api/foods/search`) và xem chi tiết thành phần, dinh dưỡng (`GET /api/foods/{id}`).
  * **Create Custom Food:** Tạo món ăn cá nhân bằng cách nhập trực tiếp dinh dưỡng trên 100g (`POST /api/foods/custom` — tự quy đổi ra giá trị theo khẩu phần chuẩn) hoặc ghép công thức từ danh sách nguyên liệu (`POST /api/foods/recipe` — tự tính snapshot dinh dưỡng và gắn nhãn dị ứng qua `FoodNutritionCalculator`), kèm tùy chọn tải ảnh JPEG/PNG ≤ 2MB lên MinIO (`POST /api/foods/custom/{id}/image`).
  * **Edit Custom Food:** Cập nhật tên, nhóm món (`FoodCategory`), khẩu phần, chỉ số dinh dưỡng trên 100g, buổi ăn phù hợp và thay thế/xóa ảnh của món cá nhân (`PUT /api/foods/custom/{id}`, `DELETE /api/foods/custom/{id}/image`).
  * **Delete Custom Food:** Xóa mềm món cá nhân (`DELETE /api/foods/custom/{id}`, đặt `deleted_at = now()`) để món không còn xuất hiện khi tìm kiếm nhưng vẫn giữ nguyên lịch sử `user_food_logs` trước đó.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`). Khi sửa/xóa, món ăn phải tồn tại (`deleted_at IS NULL`), có `source = USER_CUSTOM` và thuộc về chính người dùng (`owner_user_id == currentUserId`).
  * *Hậu điều kiện:* Dữ liệu `foods` (và `food_ingredients` nếu là recipe) cùng ảnh trên MinIO được lưu hoặc xóa mềm thành công; truy cập trái phép món hệ thống hoặc món người khác bị từ chối (`CANNOT_MODIFY_SYSTEM_FOOD`, `FORBIDDEN_FOOD_ACCESS`).

---

## 4. View Personalized Meal Plan Suggestions (Xem gợi ý thực đơn cá nhân hóa)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng tạo và xem thực đơn gợi ý cá nhân hóa trong 1–7 ngày dựa trên mục tiêu calo từ hồ sơ sức khỏe, loại trừ tuyệt đối nguyên liệu dị ứng, cảnh báo theo bệnh lý nền, tối ưu theo sở thích và ngân sách mong muốn, đồng thời áp dụng các bữa ăn được gợi ý trực tiếp vào nhật ký bữa ăn.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `View Personalized Meal Plan Suggestions` bao hàm `Login` và `Generate Meal Plan`.
  * **`<<extend>>`:** `Set Budget Preference` và `Add Suggested Meal to Meal Log` mở rộng cho `View Personalized Meal Plan Suggestions`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **Generate Meal Plan (`<<include>>`):** Gọi `POST /api/meal-plans/generate` với ngày bắt đầu (`planDate`), số ngày (`1–7`), tùy chọn ghi đè calo mục tiêu, món loại trừ (`excludedFoodIds`) và có bao gồm món cá nhân hay không; `RuleBasedMenuGenerator` và `VectorSimilarityEngine` sinh thực đơn ở trạng thái `DRAFT` (chia 4 buổi/ngày, tính tổng calo/macro, `estimatedCostVnd`, `preferenceMatchScore` và `medicalWarning`).
  * **Set Budget Preference (`<<extend>>`):** Cho phép người dùng thiết lập mức ngân sách tối đa mỗi ngày (`maxBudgetVnd`) khi cấu hình gợi ý thực đơn để thuật toán ưu tiên chọn món phù hợp chi phí.
  * **Add Suggested Meal to Meal Log (`<<extend>>`):** Lưu thực đơn (`POST /api/meal-plans/{id}/save` chuyển `DRAFT` → `SAVED`) rồi áp dụng vào nhật ký ăn uống (`POST /api/meal-plans/{id}/apply`), tạo hàng loạt bản ghi `user_food_logs` với nguồn `LogSource.MEAL_PLAN`, cập nhật `DailySummary` và đánh dấu trạng thái `APPLIED`. *(Ngoài ra BE còn hỗ trợ đổi món tương đương qua `POST /api/meal-plans/{id}/items/{itemId}/swap` và xóa thực đơn qua `DELETE /api/meal-plans/{id}`).*
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`) và đã thiết lập `UserHealthProfile` (nếu chưa có trả `PROFILE_NOT_FOUND`).
  * *Hậu điều kiện:* Thực đơn và các món ăn chi tiết được lưu trong `meal_plans` và `meal_plan_foods`; khi áp dụng, nhật ký ăn uống và `daily_summaries` của ngày tương ứng được cập nhật đầy đủ.

---

## 5. Chat with Nutrition Chatbot (Trò chuyện với Chatbot dinh dưỡng)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng tương tác với trợ lý AI dinh dưỡng để đặt câu hỏi và nhận tư vấn cá nhân hóa dựa trên hồ sơ sức khỏe, dị ứng và nhật ký ăn uống thực tế, đồng thời quản lý các phiên hội thoại của bản thân.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Chat with Nutrition Chatbot` bao hàm `Login`.
  * **`<<extend>>`:** `Start New Conversation`, `Send Message`, `View Conversation History`, và `Delete Conversation` mở rộng cho `Chat with Nutrition Chatbot`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **Start New Conversation:** Tạo phiên hội thoại mới trống (`POST /api/chat/conversations`) hoặc tự động khởi tạo phiên khi gửi tin nhắn đầu tiên (`conversationId = null`).
  * **Send Message:** Gửi câu hỏi (≤ 2.000 ký tự, có `clientMessageId` chống trùng lặp) qua endpoint streaming SSE (`POST /api/chat/messages/stream` với các sự kiện `meta`, `delta`, `replace`, `done`, `error`) hoặc REST dự phòng (`POST /api/chat/messages`). Backend nạp ngữ cảnh sức khỏe người dùng (`HealthChatContextProvider`), kiểm duyệt an toàn y khoa (`ChatSafetyService`), kiểm tra rate limit (`ChatRateLimiter`), trích xuất gợi ý món ăn (`FoodSuggestionExtractor`) và lưu cặp tin nhắn `USER`/`ASSISTANT` kèm thống kê token, `modelVersion`, `latencyMs`.
  * **View Conversation History:** Xem danh sách các cuộc hội thoại (`GET /api/chat/conversations` phân trang `page/size`) và xem lại toàn bộ tin nhắn trong một hội thoại (`GET /api/chat/conversations/{id}/messages` phân trang cursor `before/limit`).
  * **Delete Conversation:** Xóa mềm cuộc hội thoại thuộc sở hữu của người dùng (`DELETE /api/chat/conversations/{id}`, cập nhật `deleted_at`) để ẩn khỏi lịch sử trò chuyện.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`) và dịch vụ AI LLM (`ChatAiClient` / `OpenAiCompatibleChatClient`) sẵn sàng.
  * *Hậu điều kiện:* Hội thoại và tin nhắn được lưu trong `conversations` và `chat_messages`; nếu phản hồi AI bị gián đoạn, trạng thái lỗi được ghi nhận để hỗ trợ thử lại (`/api/chat/messages/{id}/retry`) và luồng SSE đóng an toàn.

---

## 6. View Dashboard Overview (Xem tổng quan Dashboard)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng theo dõi bức tranh tổng quan về tình hình dinh dưỡng, vận động và biến động cân nặng của bản thân thông qua các thẻ chỉ số và biểu đồ trực quan theo từng ngày hoặc từng giai đoạn.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `View Dashboard Overview` bao hàm `Login`.
  * **`<<extend>>`:** `View Daily Calorie Summary`, `View Macro Breakdown`, `View Weight Progress`, và `Filter by Day/Week/Month` mở rộng cho `View Dashboard Overview`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **View Daily Calorie Summary:** Hiển thị tổng hợp calo nạp vào (`caloriesConsumed`), calo tiêu hao từ vận động (`caloriesBurned`), mục tiêu calo (`targetCalories`), calo còn lại và trạng thái đạt mục tiêu (`isGoalAchieved`) từ `GET /api/daily-summaries/today` hoặc `?date=`.
  * **View Macro Breakdown:** Hiển thị chi tiết lượng và tỷ lệ phần trăm các nhóm chất đa lượng (`proteinG`, `carbsG`, `fatG`, kèm `sugarG`, `fiberG`) so với mục tiêu trong ngày/tuần.
  * **View Weight Progress:** Hiển thị cân nặng gần nhất và biểu đồ biến động cân nặng theo thời gian so với cân nặng mục tiêu dựa trên dữ liệu `GET /api/weight-logs?from=&to=`.
  * **Filter by Day/Week/Month:** Cho phép chuyển đổi khung thời gian xem báo cáo (ngày cụ thể trên thanh tuần/lịch tháng, theo tuần, hoặc chu kỳ 1/6/12 tháng) thông qua `GET /api/daily-summaries/range?from=&to=` (tối đa 90 ngày) và `GET /api/weight-logs`.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`); máy chủ hoặc bộ nhớ đệm ngoại tuyến trên thiết bị sẵn sàng.
  * *Hậu điều kiện:* Các chỉ số từ `daily_summaries`, `weight_logs` và `user_health_profiles` được truy xuất và hiển thị chính xác (thao tác chỉ đọc, không làm thay đổi dữ liệu trong CSDL).

---

## 7. Manage Friends (Quản lý bạn bè)

* **Tác nhân (Actor):** `User`
* **Mục đích / Mô tả chung:** Cho phép người dùng xây dựng mạng lưới bạn bè trong hệ thống để tương tác và theo dõi bảng xếp hạng, bao gồm xem danh sách bạn bè, tìm kiếm người dùng khác, gửi lời mời kết bạn, chấp nhận/từ chối lời mời đến và hủy kết bạn.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Friends` bao hàm `Login`.
  * **`<<extend>>`:** `View Friend List`, `Search Users`, `Send Friend Request`, `Accept/Reject Friend Request`, và `Remove Friend` mở rộng cho `Manage Friends`.
  * **Generalization:** `Accept Friend Request` và `Reject Friend Request` kế thừa từ Use Case trừu tượng `Accept/Reject Friend Request`.
* **Mô tả chức năng các Use Case con:**
  * **View Friend List:** Tải danh sách bạn bè đã kết bạn (`FriendshipStatus.ACCEPTED`) có phân trang (`GET /api/friends`) kèm avatar presigned URL và thông tin tóm tắt.
  * **Search Users:** Tìm kiếm người dùng đang hoạt động (`ACTIVE`), đã xác minh email và bật cho phép tìm thấy (`discoverable = true`) theo tên hiển thị hoặc mã kết bạn 8 ký tự (`GET /api/users/search?q=`), trả về trạng thái quan hệ hiện tại (`NONE`, `FRIENDS`, `PENDING_IN`, `PENDING_OUT`).
  * **Send Friend Request:** Gửi lời mời kết bạn theo `userId` hoặc `friendCode` (`POST /api/friends/requests`), tạo bản ghi `PENDING` trong `friendships` (nếu đối phương đã gửi trước đó thì tự động chấp nhận; kiểm tra chống tự kết bạn, giới hạn số bạn `maxFriends`, số lời mời chờ `maxPendingOut` và thời gian chờ `declineCooldown`), đồng thời phát sự kiện `FriendRequestReceivedEvent`.
  * **Accept/Reject Friend Request (Abstract):** Xử lý các lời mời kết bạn đang chờ (`PUT /api/friends/requests/{id}`, có thể xem danh sách qua `GET /api/friends/requests?direction=incoming|outgoing`):
    * *Accept Friend Request:* Chấp nhận lời mời (`ACCEPTED`), kiểm tra giới hạn bạn bè hai phía, cập nhật `respondedAt` và phát `FriendAcceptedEvent` / `FriendRequestAcceptedEvent` để xét huy hiệu.
    * *Reject Friend Request:* Từ chối lời mời (`DECLINED`), cập nhật `respondedAt` để áp dụng thời gian chờ gửi lại.
  * **Remove Friend:** Xóa quan hệ bạn bè hiện tại giữa hai người dùng (`DELETE /api/friends/{friendUserId}`).
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Người dùng đã đăng nhập (`Login`, `email_verified = true`).
  * *Hậu điều kiện:* Bảng `friendships` được cập nhật nhất quán, các sự kiện thông báo/huy hiệu được phát; các vi phạm ràng buộc trả về mã lỗi chuẩn (`CANNOT_FRIEND_SELF`, `ALREADY_FRIENDS`, `FRIEND_REQUEST_PENDING`, `FRIEND_REQUEST_COOLDOWN`, `FRIEND_LIMIT_REACHED`, `NOT_FOUND`).

---

## 8. Manage Users (Quản lý người dùng)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên giám sát và quản trị toàn bộ tài khoản trong hệ thống, bao gồm xem danh sách người dùng phân trang, tìm kiếm và lọc tài khoản, xem chi tiết hồ sơ và các phiên đăng nhập đang hoạt động, khóa hoặc mở khóa tài khoản vi phạm, thu hồi phiên đăng nhập và phân quyền vai trò.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Users` bao hàm `Login`; `Lock Account` bao hàm `Revoke Sessions`.
  * **`<<extend>>`:** `View User List` mở rộng cho `Manage Users`; `Search Users` và `View User Details` mở rộng cho `View User List`; `Lock/Unlock Account`, `Revoke Sessions`, và `Assign Role` mở rộng cho `View User Details`.
  * **Generalization:** `Lock Account` và `Unlock Account` kế thừa từ Use Case trừu tượng `Lock/Unlock Account`.
* **Mô tả chức năng các Use Case con:**
  * **View User List:** Hiển thị danh sách tài khoản phân trang từ bảng `users` (`id`, `email`, `displayName`, `avatarUrl`, `role`, `status`, `emailVerified`, `authProvider`, `createdAt`).
  * **Search Users:** Tìm kiếm theo từ khóa (`email`, `displayName`) và lọc theo `role` (`USER`/`ADMIN`), `status` (`ACTIVE`/`DISABLED`), trạng thái xác minh email hoặc nhà cung cấp đăng nhập.
  * **View User Details:** Xem chi tiết thông tin tài khoản, trạng thái hoàn thiện `UserHealthProfile` và danh sách phiên đăng nhập `refresh_tokens` còn hiệu lực (`revoked_at IS NULL`, gồm `familyId`, `deviceInfo`, `createdAt`, `expiresAt`).
  * **Lock/Unlock Account (Abstract):** Thay đổi trạng thái `users.status`:
    * *Lock Account:* Chuyển `status` từ `ACTIVE` → `DISABLED` (ngăn đăng nhập mới với lỗi `403 ACCOUNT_DISABLED`, chặn tự khóa chính mình) và **bắt buộc bao hàm `Revoke Sessions`** để vô hiệu hóa toàn bộ phiên đang chạy.
    * *Unlock Account:* Khôi phục `status` từ `DISABLED` → `ACTIVE`.
  * **Revoke Sessions:** Thu hồi một phiên cụ thể theo `familyId` hoặc toàn bộ phiên của `userId` (`refresh_tokens.revoked_at = now()`, ngắt kết nối thời gian thực trong `WebSocketSessionRegistry`), khiến client bị buộc đăng xuất khi làm mới token (`401 REFRESH_TOKEN_INVALID`).
  * **Assign Role:** Cập nhật vai trò `users.role` (`USER` ↔ `ADMIN`), chặn tự hạ quyền bản thân hoặc làm mất `ADMIN` hoạt động cuối cùng, đồng thời thu hồi refresh token để lần cấp mới kế tiếp mang claim `role` mới.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`) với JWT Access Token có `role = ADMIN` và `email_verified = true`.
  * *Hậu điều kiện:* Trạng thái tài khoản, vai trò và phiên trong PostgreSQL/`WebSocketSessionRegistry` được cập nhật đồng bộ và ghi nhật ký bảo mật (audit log).

---

## 9. Manage Foods (Quản lý món ăn)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên duy trì kho dữ liệu món ăn chuẩn của hệ thống, bao gồm thêm món mới, cập nhật thông tin dinh dưỡng và hình ảnh, ẩn các món ăn không còn phù hợp mà không làm hỏng dữ liệu nhật ký ăn uống cũ, và kiểm duyệt các món ăn do người dùng đóng góp.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Foods` bao hàm `Login`.
  * **`<<extend>>`:** `Add Food`, `Update Food`, `Hide Food`, và `Review User-Submitted Foods` mở rộng cho `Manage Foods`.
  * **Generalization:** `Approve Submitted Food` và `Reject Submitted Food` kế thừa từ Use Case trừu tượng `Review User-Submitted Foods`.
* **Mô tả chức năng các Use Case con:**
  * **Add Food:** Thêm món ăn hệ thống mới (`source = SYSTEM`, `owner_user_id = null`, `is_verified = true`) vào `foods` và `food_ingredients`, nhập tên, nhóm món (`FoodCategory`), khẩu phần chuẩn, dinh dưỡng trên 100g/khẩu phần, liên kết nguyên liệu dị ứng, buổi ăn phù hợp (`suitableMealTypes`), giá tham khảo (`referencePriceVnd`), mã vạch và ảnh lưu trên MinIO.
  * **Update Food:** Chỉnh sửa thông tin dinh dưỡng, nguyên liệu, giá tham khảo, ảnh hoặc mã vạch của món ăn và tự động tính lại chỉ số dinh dưỡng theo khẩu phần.
  * **Hide Food:** Ẩn món ăn khỏi kết quả tìm kiếm công khai bằng cách xóa mềm (`foods.deleted_at = now()`), giữ nguyên vẹn các snapshot đã lưu trong `user_food_logs` và `meal_plan_foods`.
  * **Review User-Submitted Foods (Abstract):** Kiểm duyệt các món ăn từ người dùng đóng góp hoặc nguồn ngoài chưa xác minh (`is_verified = false`):
    * *Approve Submitted Food:* Chuẩn hóa dữ liệu dinh dưỡng/dị ứng và duyệt chuyển thành món công khai dùng chung (`source = SYSTEM`, `owner_user_id = null`, `is_verified = true`).
    * *Reject Submitted Food:* Từ chối đưa vào kho dữ liệu chung (giữ ở phạm vi cá nhân hoặc ẩn nếu vi phạm).
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`, `role = ADMIN`, `email_verified = true`); PostgreSQL và MinIO hoạt động bình thường.
  * *Hậu điều kiện:* Dữ liệu `foods` và `food_ingredients` được cập nhật chính xác, ảnh trên MinIO được đồng bộ (dọn ảnh thừa nếu lỗi), không làm sai lệch nhật ký ăn uống lịch sử.

---

## 10. Manage Ingredients (Quản lý nguyên liệu)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên quản lý danh mục nguyên liệu chuẩn của hệ thống dùng cho công thức món ăn và bộ lọc dị ứng toàn cục, bao gồm thêm mới, chỉnh sửa chỉ số dinh dưỡng, vô hiệu hóa nguyên liệu cũ và gắn/gỡ cờ dị ứng.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Ingredients` bao hàm `Login`.
  * **`<<extend>>`:** `Add Ingredient`, `Update Ingredient`, `Deactivate Ingredient`, và `Flag Allergen` mở rộng cho `Manage Ingredients`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **Add Ingredient:** Tạo nguyên liệu chuẩn hệ thống (`source = SYSTEM`, `owner_user_id = null`) kèm mã định danh duy nhất `code`, tên và chỉ số dinh dưỡng trên 100g (calo, protein, carbs, fat, sugar, fiber; kiểm tra tổng `protein + carbs + fat <= 105g/100g`).
  * **Update Ingredient:** Cập nhật thông tin và giá trị dinh dưỡng trên 100g của nguyên liệu, đồng thời kích hoạt tính lại snapshot dinh dưỡng cho các món recipe liên quan.
  * **Deactivate Ingredient:** Vô hiệu hóa mềm nguyên liệu (`is_active = false`) để không xuất hiện khi tạo món mới hoặc khai báo dị ứng mới, nhưng vẫn bảo toàn các liên kết `food_ingredients` và `user_allergies` đã có.
  * **Flag Allergen:** Đánh dấu hoặc bỏ đánh dấu cờ dị ứng (`is_allergen = true/false`) trên các nguyên liệu hệ thống, tác động trực tiếp tới danh sách dị ứng qua `IngredientLookup` (`GET /api/ingredients?allergenOnly=true`) trong màn hình hồ sơ sức khỏe và bộ lọc thực đơn.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`, `role = ADMIN`, `email_verified = true`).
  * *Hậu điều kiện:* Bảng `ingredients` được cập nhật nhất quán; nguyên liệu `USER_CUSTOM` của cá nhân không bị trộn vào bộ lọc dị ứng dùng chung.

---

## 11. Manage Badges (Quản lý huy hiệu)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên thiết lập và quản trị hệ thống huy hiệu thành tích (gamification) nhằm tạo động lực cho người dùng, bao gồm xem danh sách huy hiệu, tạo huy hiệu mới, cập nhật cấu hình huy hiệu và bật/tắt trạng thái áp dụng của huy hiệu.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Badges` bao hàm `Login`.
  * **`<<extend>>`:** `View Badges`, `Create Badge`, `Update Badge`, và `Activate/Deactivate Badge` mở rộng cho `Manage Badges`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **View Badges:** Xem danh sách toàn bộ huy hiệu trong hệ thống qua `GET /api/admin/badges`, sắp xếp tăng dần theo `sortOrder` và `code`.
  * **Create Badge:** Tạo huy hiệu mới qua `POST /api/admin/badges` với mã `code` duy nhất, `name`, `description`, `iconKey`, loại điều kiện `ruleType` (`STREAK_DAYS`, `FIRST_LOG`, `FRIENDS_COUNT`, `CHALLENGES_COMPLETED`, `WEIGHT_GOAL_REACHED`, `CHALLENGE`), ngưỡng `threshold` (bắt buộc `> 0` với các rule cần ngưỡng), điểm thưởng `points`, `sortOrder` và trạng thái `active`.
  * **Update Badge:** Chỉnh sửa thông tin, điều kiện và điểm thưởng của huy hiệu hiện có qua `PUT /api/admin/badges/{id}`.
  * **Activate/Deactivate Badge:** Chuyển đổi cờ `active` (`true`/`false`) qua `PUT /api/admin/badges/{id}` để ngừng hoặc tiếp tục cấp phát huy hiệu mới mà không làm mất huy hiệu người dùng đã đạt (`user_badges`).
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`, `role = ADMIN`, `email_verified = true`).
  * *Hậu điều kiện:* Dữ liệu `badges` được lưu và kiểm tra hợp lệ (`ruleType`, `threshold`, trùng `code`); lỗi trả về `VALIDATION_ERROR` hoặc `NOT_FOUND`.

---

## 12. Manage Challenges (Quản lý thử thách)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên thiết lập và quản lý các thử thách sức khỏe theo thời hạn dành cho người dùng, bao gồm xem danh sách thử thách, tạo thử thách mới, chỉnh sửa thông tin thử thách và kích hoạt/vô hiệu hóa thử thách.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Challenges` bao hàm `Login`.
  * **`<<extend>>`:** `View Challenges`, `Create Challenge`, `Update Challenge`, và `Activate/Deactivate Challenge` mở rộng cho `Manage Challenges`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **View Challenges:** Xem danh sách toàn bộ thử thách qua `GET /api/admin/challenges`, sắp xếp tăng dần theo `endDate`.
  * **Create Challenge:** Tạo thử thách mới qua `POST /api/admin/challenges` với `title`, `description`, chỉ số đo lường `metric` (`ChallengeMetric`), giá trị mục tiêu `targetValue > 0`, khoảng thời gian `startDate`–`endDate` (`endDate >= startDate`), điểm thưởng `pointsReward`, huy hiệu gắn kèm tùy chọn `badgeId` (phải đang `active` và có `ruleType = CHALLENGE`) và trạng thái `active`.
  * **Update Challenge:** Cập nhật thông tin thử thách qua `PUT /api/admin/challenges/{id}`; hệ thống bảo vệ tính toàn vẹn bằng cách chặn thay đổi `metric` hoặc `targetValue` nếu đã có người dùng tham gia (`user_challenges` tồn tại, trả lỗi `CHALLENGE_LOCKED`).
  * **Activate/Deactivate Challenge:** Bật hoặc tắt trạng thái `active` của thử thách qua `PUT /api/admin/challenges/{id}` mà không xóa dữ liệu tham gia lịch sử trong `user_challenges`.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`, `role = ADMIN`, `email_verified = true`).
  * *Hậu điều kiện:* Dữ liệu `challenges` được cập nhật hợp lệ; vi phạm ngày, huy hiệu gắn kèm hoặc sửa thử thách đã khóa trả lỗi `INVALID_PARAMETER`, `NOT_FOUND` hoặc `CHALLENGE_LOCKED`.

---

## 13. Manage Notifications (Quản lý thông báo)

* **Tác nhân (Actor):** `Admin`
* **Mục đích / Mô tả chung:** Cho phép Quản trị viên quản lý việc phát hành thông báo hệ thống tới người dùng, bao gồm tạo nội dung thông báo gửi ngay, lên lịch gửi thông báo theo thời gian định sẵn và theo dõi lịch sử gửi thông báo.
* **Quan hệ Use Case:**
  * **`<<include>>`:** `Manage Notifications` bao hàm `Login`.
  * **`<<extend>>`:** `Create Notification`, `Schedule Notification`, và `View Notification History` mở rộng cho `Manage Notifications`.
  * **Generalization:** Không có.
* **Mô tả chức năng các Use Case con:**
  * **Create Notification:** Tạo thông báo hệ thống (`NotificationType.SYSTEM`, `title` ≤ 200 ký tự, `body` ≤ 1.000 ký tự, `data` JSON tùy chọn, `dedupeKey` chống gửi trùng và đối tượng người nhận), lưu vào bảng `notifications` (tuân thủ `NotificationSettings` và `NotificationPolicy`) và kích hoạt gửi đẩy qua `NotificationCreatedEvent` / `PushDispatcher` (FCM tới `device_tokens`).
  * **Schedule Notification:** Thiết lập lịch gửi tự động theo thời điểm hoặc chu kỳ định sẵn thông qua hạ tầng lập lịch (`ReminderScheduler` / `ReminderEngine`) để hệ thống tự động phát hành khi đến hạn.
  * **View Notification History:** Theo dõi danh sách và chi tiết lịch sử thông báo đã tạo/gửi/lên lịch (`createdAt`, `pushedAt`, trạng thái đọc `is_read`, `readAt` và trạng thái xử lý), hỗ trợ lọc hoặc hủy lịch gửi đang chờ.
* **Tiền điều kiện & Hậu điều kiện:**
  * *Tiền điều kiện:* Quản trị viên đã đăng nhập (`Login`, `role = ADMIN`, `email_verified = true`); dịch vụ đẩy thông báo (`PushDispatcher` / FCM) và PostgreSQL hoạt động bình thường.
  * *Hậu điều kiện:* Thông báo và lịch gửi được lưu trữ và phân phối đúng đối tượng, tránh trùng lặp qua `dedupe_key`.

---

## Phụ lục: 2 Use Case quản lý mật khẩu (User)

Ngoài 13 Use Case chính theo từng module ở trên, nhóm xác thực tài khoản còn có 2 Use Case chi tiết đã phân tích đối chiếu mã nguồn `AuthController`, `PasswordResetService` và `AuthServiceImpl`:

1. **Forgot Password (Quên mật khẩu — `User`):**
   * *Quan hệ:* `Forgot Password` **`<<include>>`** 3 bước bắt buộc: `Request Password Reset`, `Verify OTP`, `Set New Password` (không `<<include>> Login` vì đây là luồng công khai `/api/auth/forgot-password` và `/api/auth/reset-password`).
   * *Chức năng:* Người dùng yêu cầu gửi mã OTP 6 chữ số qua email (có giới hạn tần suất `AuthRateLimiter`, hiệu lực giới hạn và chống dò email bằng cách luôn trả `200 OK`); sau đó nhập OTP và mật khẩu mới (`reset-password`) để xác thực mã băm HMAC-SHA256 trong `password_reset_tokens` (tối đa `maxOtpAttempts` lần thử), cập nhật mật khẩu BCrypt, đánh dấu `email_verified = true` và thu hồi toàn bộ `refresh_tokens`.
2. **Change Password (Đổi mật khẩu — `User`):**
   * *Quan hệ:* `Change Password` **`<<include>>`** `Login`, `Verify Current Password`, và `Update New Password`.
   * *Chức năng:* Người dùng đã đăng nhập (`POST /api/auth/change-password`) nhập mật khẩu hiện tại và mật khẩu mới (8–72 ký tự, có chữ và số, tối đa 72 byte UTF-8). Hệ thống từ chối tài khoản chỉ dùng Google chưa có mật khẩu (`PASSWORD_NOT_SET`), kiểm tra mật khẩu hiện tại (`INVALID_CURRENT_PASSWORD`) và kiểm tra mật khẩu mới phải khác mật khẩu cũ (`PASSWORD_UNCHANGED`), sau đó lưu mật khẩu mới, thu hồi toàn bộ refresh token cũ và cấp cặp token mới cho phiên hiện tại.
