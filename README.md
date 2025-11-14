<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Essence Marketing Dashboard</title>
    <style>
        /* 1. GLOBAL STYLES & RESET */
        :root {
            --bg-primary: #121212;
            --bg-secondary: #1e1e1e;
            --bg-tertiary: #2a2a2a;
            --text-primary: #e0e0e0;
            --text-secondary: #a0a0a0;
            --accent-primary: #ffffff;
            --accent-danger: #e57373;
            --border-color: #333;
            --font-main: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            font-family: var(--font-main);
            background-color: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            height: 100vh;
            overflow: hidden;
        }

        body {
            display: flex;
        }

        h1, h2, h3 {
            font-weight: 600;
            color: var(--accent-primary);
            margin-bottom: 1rem;
        }

        /* 2. LAYOUT: SIDEBAR + MAIN CONTENT */
        #sidebar {
            width: 220px;
            background-color: var(--bg-primary);
            border-right: 1px solid var(--border-color);
            padding: 2rem 1.5rem;
            height: 100vh;
            display: flex;
            flex-direction: column;
            flex-shrink: 0;
        }

        #sidebar .logo {
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: 1px;
            color: var(--accent-primary);
            margin-bottom: 2.5rem;
            text-align: center;
        }

        #sidebar nav ul {
            list-style: none;
        }

        #sidebar nav li {
            margin-bottom: 0.75rem;
        }

        #sidebar nav a {
            display: block;
            color: var(--text-secondary);
            text-decoration: none;
            padding: 0.75rem 1rem;
            border-radius: 6px;
            font-weight: 500;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        #sidebar nav a:hover {
            background-color: var(--bg-tertiary);
            color: var(--text-primary);
        }

        #sidebar nav a.active {
            background-color: var(--bg-secondary);
            color: var(--accent-primary);
            font-weight: 600;
        }

        #main-content {
            flex-grow: 1;
            height: 100vh;
            overflow-y: auto;
            background-color: var(--bg-secondary);
        }

        .content-section {
            display: none; /* Hidden by default */
            padding: 2.5rem;
        }

        .content-section.active {
            display: block; /* Shown by JS */
        }

        /* 3. COMMON COMPONENTS (Forms, Buttons, Cards) */
        .form-container {
            background-color: var(--bg-primary);
            padding: 1.5rem;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            margin-bottom: 2rem;
        }

        .form-group {
            margin-bottom: 1rem;
        }

        .form-group label {
            display: block;
            font-weight: 500;
            margin-bottom: 0.5rem;
            color: var(--text-secondary);
        }

        input[type="text"],
        input[type="number"],
        input[type="date"],
        textarea,
        select {
            width: 100%;
            background-color: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            color: var(--text-primary);
            padding: 0.75rem 1rem;
            border-radius: 6px;
            font-family: var(--font-main);
            font-size: 1rem;
        }

        textarea {
            min-height: 120px;
            resize: vertical;
        }

        .btn {
            background-color: var(--accent-primary);
            color: var(--bg-primary);
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            transition: opacity 0.2s ease;
        }

        .btn:hover {
            opacity: 0.85;
        }

        .btn-danger {
            background-color: transparent;
            color: var(--accent-danger);
            font-weight: 500;
            padding: 0.25rem;
            font-size: 0.85rem;
            text-transform: none;
            letter-spacing: 0;
        }

        .btn-danger:hover {
            text-decoration: underline;
        }
        
        .btn-edit {
            background-color: transparent;
            color: #73aee5;
            font-weight: 500;
            padding: 0.25rem;
            font-size: 0.85rem;
            text-transform: none;
            letter-spacing: 0;
            margin-right: 10px;
        }

        .card {
            background-color: var(--bg-primary);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 1.5rem;
            margin-bottom: 1rem;
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .card-title {
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-primary);
        }

        .card-content {
            color: var(--text-secondary);
        }

        /* 4. SPECIFIC SECTION STYLES */

        /* 4.1. Ideas */
        .priority {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 12px;
            font-size: 0.8rem;
            font-weight: 600;
        }
        .priority-high { background-color: #5c2b2b; color: var(--accent-danger); }
        .priority-medium { background-color: #5c4e2b; color: #e5c473; }
        .priority-low { background-color: #2b5c3b; color: #73e59b; }

        /* 4.2. Calendar */
        #calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 1px;
            background-color: var(--border-color);
            border: 1px solid var(--border-color);
        }
        .calendar-header {
            text-align: center;
            padding: 0.75rem 0.5rem;
            background-color: var(--bg-primary);
            font-weight: 600;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }
        .calendar-day {
            min-height: 120px;
            padding: 0.75rem;
            background-color: var(--bg-primary);
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s ease;
        }
        .calendar-day:hover {
            background-color: var(--bg-tertiary);
        }
        .calendar-day.other-month {
            background-color: var(--bg-secondary);
            color: #555;
            cursor: not-allowed;
        }
        .calendar-day .day-number {
            font-size: 0.9rem;
        }
        .calendar-event {
            font-size: 0.8rem;
            padding: 0.25rem 0.5rem;
            background-color: var(--bg-tertiary);
            border-radius: 4px;
            margin-top: 0.5rem;
            color: var(--text-primary);
            word-wrap: break-word;
            white-space: pre-wrap;
        }
        #calendar-header-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }
        #calendar-header-controls button {
            background: var(--bg-tertiary);
            color: var(--text-primary);
            border: 1px solid var(--border-color);
            padding: 0.5rem 1rem;
        }

        /* 4.3. Assets */
        #asset-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1rem;
        }
        .asset-card {
            border: 1px solid var(--border-color);
            background: var(--bg-primary);
            border-radius: 8px;
            overflow: hidden;
        }
        .asset-card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }
        .asset-card-info {
            padding: 1rem;
        }
        .asset-card-info p {
            font-size: 0.9rem;
            color: var(--text-secondary);
            word-wrap: break-word;
        }
        .asset-card-info button {
            margin-top: 0.5rem;
            width: 100%;
        }

        /* 4.4. Ads Manager */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 1.5rem;
        }
        th, td {
            border: 1px solid var(--border-color);
            padding: 0.75rem 1rem;
            text-align: left;
        }
        th {
            background-color: var(--bg-tertiary);
            color: var(--text-primary);
            font-size: 0.9rem;
            text-transform: uppercase;
        }
        td {
            background-color: var(--bg-primary);
            font-size: 0.95rem;
        }
        .ads-summary {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }
        .summary-card {
            background-color: var(--bg-primary);
            padding: 1.5rem;
            border-radius: 8px;
            border: 1px solid var(--border-color);
        }
        .summary-card h4 {
            font-size: 1rem;
            color: var(--text-secondary);
            font-weight: 500;
            margin-bottom: 0.5rem;
        }
        .summary-card p {
            font-size: 1.75rem;
            font-weight: 700;
            color: var(--accent-primary);
        }

        /* 4.5. Notes */
        #notes-container {
            display: flex;
            gap: 2rem;
        }
        #quick-notes {
            flex-basis: 50%;
        }
        #checklist-container {
            flex-basis: 50%;
        }
        #note-textarea {
            height: 400px;
            background-color: var(--bg-primary);
            border: 1px solid var(--border-color);
        }
        #checklist-list .checklist-item {
            display: flex;
            align-items: center;
            background: var(--bg-primary);
            padding: 0.75rem 1rem;
            border-radius: 6px;
            margin-bottom: 0.5rem;
            border: 1px solid var(--border-color);
        }
        #checklist-list .checklist-item input[type="checkbox"] {
            width: auto;
            margin-right: 1rem;
        }
        #checklist-list .checklist-item span {
            flex-grow: 1;
        }
        #checklist-list .checklist-item.done span {
            text-decoration: line-through;
            color: var(--text-secondary);
        }

    </style>
</head>
<body>

    <aside id="sidebar">
        <div class="logo">ESSENCE MKTG</div>
        <nav>
            <ul>
                <li><a href="#ideas" class="nav-link active">💡 Quản lý Ý tưởng</a></li>
                <li><a href="#calendar" class="nav-link">🗓️ Lịch Đăng bài</a></li>
                <li><a href="#assets" class="nav-link">🖼️ Bộ Tài nguyên</a></li>
                <li><a href="#captions" class="nav-link">✍️ Quản lý Caption</a></li>
                <li><a href="#ads" class="nav-link">📊 Quản lý Ads</a></li>
                <li><a href="#notes" class="nav-link">🗒️ Ghi chú & Checklist</a></li>
            </ul>
        </nav>
    </aside>

    <main id="main-content">

        <section id="section-ideas" class="content-section active">
            <h2>💡 Quản lý Ý tưởng (Idea Bank)</h2>
            <div class="form-container">
                <form id="form-add-idea">
                    <input type="hidden" id="idea-edit-id">
                    <div class="form-group">
                        <label for="idea-text">Ý tưởng mới</label>
                        <textarea id="idea-text" placeholder="VD: Chụp lookbook mới với chủ đề 'Urban Monochrome'..." required></textarea>
                    </div>
                    <div class="form-group">
                        <label for="idea-priority">Mức độ ưu tiên</label>
                        <select id="idea-priority">
                            <option value="low">Thấp</option>
                            <option value="medium" selected>Trung bình</option>
                            <option value="high">Cao</option>
                        </select>
                    </div>
                    <button type="submit" class="btn" id="btn-submit-idea">Thêm Ý tưởng</button>
                    <button type="button" class="btn btn-danger" id="btn-cancel-edit" style="display: none;">Hủy Sửa</button>
                </form>
            </div>
            
            <h3>Danh sách ý tưởng</h3>
            <div id="ideas-list">
                </div>
        </section>

        <section id="section-calendar" class="content-section">
            <h2>🗓️ Lịch Đăng bài</h2>
            <div id="calendar-header-controls">
                <button id="btn-prev-month">‹ Tháng trước</button>
                <h3 id="calendar-month-year"></h3>
                <button id="btn-next-month">Tháng sau ›</button>
            </div>
            <div class="calendar-header">
                <div>Chủ Nhật</div>
                <div>Thứ 2</div>
                <div>Thứ 3</div>
                <div>Thứ 4</div>
                <div>Thứ 5</div>
                <div>Thứ 6</div>
                <div>Thứ 7</div>
            </div>
            <div id="calendar-grid">
                </div>
        </section>

        <section id="section-assets" class="content-section">
            <h2>🖼️ Bộ Tài nguyên (Assets)</h2>
            <div class="form-container">
                <form id="form-add-asset">
                    <div class="form-group">
                        <label for="asset-file">Upload Ảnh/Video</label>
                        <input type="file" id="asset-file" accept="image/*,video/*" required>
                    </div>
                    <button type="submit" class="btn">Thêm Tài nguyên</button>
                </form>
                <p style="color: var(--text-secondary); font-size: 0.9rem; margin-top: 1rem;">
                    <strong>Lưu ý:</strong> Dữ liệu được lưu trên trình duyệt (localStorage) và có giới hạn (khoảng 5MB). Không nên upload file quá lớn.
                </p>
            </div>
            
            <h3>Thư viện tài nguyên</h3>
            <div id="asset-grid">
                </div>
        </section>

        <section id="section-captions" class="content-section">
            <h2>✍️ Quản lý Caption & Hashtag</h2>
            <div class="form-container">
                <form id="form-add-caption">
                    <div class="form-group">
                        <label for="caption-theme">Chủ đề (VD: New Arrival, Promotion)</label>
                        <input type="text" id="caption-theme" placeholder="VD: BST Mùa Đông" required>
                    </div>
                    <div class="form-group">
                        <label for="caption-text">Nội dung Caption mẫu</label>
                        <textarea id="caption-text" placeholder="Essence Atelier - Nét tối giản..." required></textarea>
                    </div>
                    <div class="form-group">
                        <label for="caption-hashtags">Bộ Hashtag</label>
                        <input type="text" id="caption-hashtags" placeholder="#essence #minimal #luxuryfashion...">
                    </div>
                    <button type="submit" class="btn">Lưu Caption</button>
                </form>
            </div>

            <h3>Thư viện Caption</h3>
            <div id="captions-list">
                </div>
        </section>

        <section id="section-ads" class="content-section">
            <h2>📊 Quản lý Chiến dịch Quảng cáo</h2>

            <div class="ads-summary">
                <div class="summary-card">
                    <h4>Tổng Chi phí</h4>
                    <p id="summary-total-budget">0 ₫</p>
                </div>
                <div class="summary-card">
                    <h4>Tổng Doanh thu</h4>
                    <p id="summary-total-revenue">0 ₫</p>
                </div>
                <div class="summary-card">
                    <h4>ROAS Trung bình</h4>
                    <p id="summary-avg-roas">0.00</p>
                </div>
                <div class="summary-card">
                    <h4>Chi phí / Đơn (CPO)</h4>
                    <p id="summary-avg-cpo">0 ₫</p>
                </div>
            </div>

            <div class="form-container" style="margin-top: 2rem;">
                <form id="form-add-ad">
                    <h3>Thêm chiến dịch mới</h3>
                    <div class="form-group">
                        <label for="ad-campaign">Tên Chiến dịch</label>
                        <input type="text" id="ad-campaign" placeholder="VD: Meta - Lookbook T11" required>
                    </div>
                    <div class="form-group">
                        <label for="ad-budget">Ngân sách (Chi phí)</label>
                        <input type="number" id="ad-budget" placeholder="5000000" required>
                    </div>
                    <div class="form-group">
                        <label for="ad-revenue">Doanh thu</label>
                        <input type="number" id="ad-revenue" placeholder="15000000" required>
                    </div>
                    <div class="form-group">
                        <label for="ad-orders">Tổng số đơn hàng</label>
                        <input type="number" id="ad-orders" placeholder="50" required>
                    </div>
                    <button type="submit" class="btn">Thêm Dữ liệu</button>
                </form>
            </div>

            <h3>Chi tiết Chiến dịch</h3>
            <table>
                <thead>
                    <tr>
                        <th>Chiến dịch</th>
                        <th>Chi phí</th>
                        <th>Doanh thu</th>
                        <th>Số đơn</th>
                        <th>ROAS</th>
                        <th>Chi phí/Đơn (CPO)</th>
                        <th></th>
                    </tr>
                </thead>
                <tbody id="ads-table-body">
                    </tbody>
            </table>
        </section>

        <section id="section-notes" class="content-section">
            <h2>🗒️ Ghi chú & Checklist</h2>
            <div id="notes-container">
                <div id="quick-notes">
                    <h3>Ghi chú nhanh</h3>
                    <div class="form-group">
                        <textarea id="note-textarea" placeholder="Ghi lại mọi thứ..."></textarea>
                    </div>
                </div>
                <div id="checklist-container">
                    <h3>Checklist Công việc</h3>
                    <div class="form-container" style="padding: 1rem; margin-bottom: 1rem;">
                        <form id="form-add-checklist-item" style="display: flex; gap: 1rem;">
                            <input type="text" id="checklist-item-text" placeholder="Việc cần làm mới..." style="flex-grow: 1;" required>
                            <button type="submit" class="btn">Thêm</button>
                        </form>
                    </div>
                    <div id="checklist-list">
                        </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            // ======== 1. STATE & LOCALSTORAGE ========
            let db = {};
            let currentCalendarDate = new Date();

            // Helper to format currency
            const formatCurrency = (num) => new Intl.NumberFormat('vi-VN', { style: 'currency', currency: 'VND' }).format(num);

            // Load data from localStorage
            function loadDatabase() {
                db = {
                    ideas: JSON.parse(localStorage.getItem('mktg_ideas')) || [],
                    calendar: JSON.parse(localStorage.getItem('mktg_calendar')) || {},
                    assets: JSON.parse(localStorage.getItem('mktg_assets')) || [],
                    captions: JSON.parse(localStorage.getItem('mktg_captions')) || [],
                    ads: JSON.parse(localStorage.getItem('mktg_ads')) || [],
                    notes: JSON.parse(localStorage.getItem('mktg_notes')) || { text: '', checklist: [] }
                };
            }

            // Save specific key to localStorage
            function saveData(key) {
                localStorage.setItem(`mktg_${key}`, JSON.stringify(db[key]));
            }

            // ======== 2. NAVIGATION ========
            const navLinks = document.querySelectorAll('.nav-link');
            const contentSections = document.querySelectorAll('.content-section');

            function showSection(targetId) {
                // Remove 'active' from all sections and links
                contentSections.forEach(section => section.classList.remove('active'));
                navLinks.forEach(link => link.classList.remove('active'));

                // Add 'active' to the target section and link
                document.querySelector(targetId).classList.add('active');
                document.querySelector(`a[href="${targetId}"]`).classList.add('active');
            }

            // Sidebar navigation listener
            document.querySelector('#sidebar nav').addEventListener('click', (e) => {
                if (e.target.tagName === 'A') {
                    e.preventDefault();
                    const targetId = e.target.getAttribute('href');
                    showSection(targetId);
                }
            });

            // ======== 3. SECTION: IDEAS (CRUD) ========
            const ideaForm = document.getElementById('form-add-idea');
            const ideaList = document.getElementById('ideas-list');
            const ideaText = document.getElementById('idea-text');
            const ideaPriority = document.getElementById('idea-priority');
            const ideaEditId = document.getElementById('idea-edit-id');
            const btnSubmitIdea = document.getElementById('btn-submit-idea');
            const btnCancelEdit = document.getElementById('btn-cancel-edit');

            function renderIdeas() {
                ideaList.innerHTML = '';
                if (db.ideas.length === 0) {
                    ideaList.innerHTML = '<p style="color: var(--text-secondary);">Chưa có ý tưởng nào. Hãy thêm ở trên!</p>';
                    return;
                }
                
                // Sort by priority (High > Medium > Low)
                const priorityOrder = { high: 1, medium: 2, low: 3 };
                const sortedIdeas = [...db.ideas].sort((a, b) => priorityOrder[a.priority] - priorityOrder[b.priority]);

                sortedIdeas.forEach(idea => {
                    const priorityClass = `priority-${idea.priority}`;
                    const priorityText = idea.priority.charAt(0).toUpperCase() + idea.priority.slice(1);

                    const card = document.createElement('div');
                    card.className = 'card';
                    card.innerHTML = `
                        <div class="card-header">
                            <span class="priority ${priorityClass}">${priorityText}</span>
                            <div>
                                <button class="btn btn-edit" data-id="${idea.id}">Sửa</button>
                                <button class="btn btn-danger" data-id="${idea.id}">Xóa</button>
                            </div>
                        </div>
                        <div class="card-content" style="white-space: pre-wrap;">${idea.text}</div>
                    `;
                    ideaList.appendChild(card);
                });
            }

            ideaForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const id = ideaEditId.value;
                const text = ideaText.value;
                const priority = ideaPriority.value;

                if (id) {
                    // Update existing idea
                    const index = db.ideas.findIndex(idea => idea.id == id);
                    if (index > -1) {
                        db.ideas[index] = { ...db.ideas[index], text, priority };
                    }
                } else {
                    // Add new idea
                    const newIdea = {
                        id: Date.now(),
                        text: text,
                        priority: priority
                    };
                    db.ideas.push(newIdea);
                }
                
                saveData('ideas');
                renderIdeas();
                resetIdeaForm();
            });
            
            function resetIdeaForm() {
                ideaForm.reset();
                ideaEditId.value = '';
                btnSubmitIdea.textContent = 'Thêm Ý tưởng';
                btnCancelEdit.style.display = 'none';
            }

            btnCancelEdit.addEventListener('click', resetIdeaForm);

            ideaList.addEventListener('click', (e) => {
                const id = e.target.dataset.id;
                if (!id) return;

                if (e.target.classList.contains('btn-danger')) {
                    // Delete
                    if (confirm('Bạn có chắc muốn xóa ý tưởng này?')) {
                        db.ideas = db.ideas.filter(idea => idea.id != id);
                        saveData('ideas');
                        renderIdeas();
                    }
                } else if (e.target.classList.contains('btn-edit')) {
                    // Edit
                    const idea = db.ideas.find(idea => idea.id == id);
                    if (idea) {
                        ideaEditId.value = idea.id;
                        ideaText.value = idea.text;
                        ideaPriority.value = idea.priority;
                        btnSubmitIdea.textContent = 'Cập nhật Ý tưởng';
                        btnCancelEdit.style.display = 'inline-block';
                        window.scrollTo(0, 0);
                        ideaText.focus();
                    }
                }
            });

            // ======== 4. SECTION: CALENDAR ========
            const calendarGrid = document.getElementById('calendar-grid');
            const monthYearHeader = document.getElementById('calendar-month-year');
            const btnPrevMonth = document.getElementById('btn-prev-month');
            const btnNextMonth = document.getElementById('btn-next-month');

            function renderCalendar() {
                calendarGrid.innerHTML = '';
                const year = currentCalendarDate.getFullYear();
                const month = currentCalendarDate.getMonth(); // 0-11

                monthYearHeader.textContent = `Tháng ${month + 1}, ${year}`;

                const firstDayOfMonth = new Date(year, month, 1).getDay(); // 0 = Sunday
                const daysInMonth = new Date(year, month + 1, 0).getDate();

                // Get days from previous month
                const daysInPrevMonth = new Date(year, month, 0).getDate();
                for (let i = firstDayOfMonth; i > 0; i--) {
                    const day = daysInPrevMonth - i + 1;
                    calendarGrid.innerHTML += `<div class="calendar-day other-month">
                        <div class="day-number">${day}</div>
                    </div>`;
                }

                // Current month's days
                for (let i = 1; i <= daysInMonth; i++) {
                    const dateString = `${year}-${String(month + 1).padStart(2, '0')}-${String(i).padStart(2, '0')}`;
                    const event = db.calendar[dateString] || '';
                    const eventHtml = event ? `<div class="calendar-event">${event}</div>` : '';

                    calendarGrid.innerHTML += `
                        <div class="calendar-day" data-date="${dateString}">
                            <div class="day-number">${i}</div>
                            ${eventHtml}
                        </div>
                    `;
                }

                // Days from next month
                const lastDayIndex = new Date(year, month, daysInMonth).getDay();
                const nextDays = 7 - lastDayIndex - 1;
                for (let i = 1; i <= nextDays; i++) {
                     calendarGrid.innerHTML += `<div class="calendar-day other-month">
                        <div class="day-number">${i}</div>
                    </div>`;
                }
            }
            
            btnPrevMonth.addEventListener('click', () => {
                currentCalendarDate.setMonth(currentCalendarDate.getMonth() - 1);
                renderCalendar();
            });

            btnNextMonth.addEventListener('click', () => {
                currentCalendarDate.setMonth(currentCalendarDate.getMonth() + 1);
                renderCalendar();
            });

            calendarGrid.addEventListener('click', (e) => {
                const dayCell = e.target.closest('.calendar-day');
                if (dayCell && !dayCell.classList.contains('other-month')) {
                    const date = dayCell.dataset.date;
                    const currentEvent = db.calendar[date] || '';
                    const newEvent = prompt(`Nội dung đăng cho ngày ${date}:`, currentEvent);

                    if (newEvent !== null) { // User didn't click cancel
                        db.calendar[date] = newEvent;
                        saveData('calendar');
                        renderCalendar();
                    }
                }
            });

            // ======== 5. SECTION: ASSETS ========
            const assetForm = document.getElementById('form-add-asset');
            const assetGrid = document.getElementById('asset-grid');
            const assetFile = document.getElementById('asset-file');

            function renderAssets() {
                assetGrid.innerHTML = '';
                db.assets.forEach(asset => {
                    const card = document.createElement('div');
                    card.className = 'asset-card';
                    
                    let mediaHtml;
                    if (asset.type.startsWith('image/')) {
                        mediaHtml = `<img src="${asset.dataUrl}" alt="${asset.name}">`;
                    } else if (asset.type.startsWith('video/')) {
                        mediaHtml = `<video controls width="100%" style="height: 180px; background: #000;"><source src="${asset.dataUrl}" type="${asset.type}"></video>`;
                    }

                    card.innerHTML = `
                        ${mediaHtml}
                        <div class="asset-card-info">
                            <p>${asset.name}</p>
                            <button class="btn btn-danger" data-id="${asset.id}">Xóa</button>
                        </div>
                    `;
                    assetGrid.appendChild(card);
                });
            }

            assetForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const file = assetFile.files[0];
                if (!file) return;

                const reader = new FileReader();
                reader.onload = (event) => {
                    const newAsset = {
                        id: Date.now(),
                        name: file.name,
                        type: file.type,
                        dataUrl: event.target.result
                    };
                    db.assets.push(newAsset);
                    saveData('assets');
                    renderAssets();
                    assetForm.reset();
                };
                reader.readAsDataURL(file);
            });

            assetGrid.addEventListener('click', (e) => {
                if (e.target.classList.contains('btn-danger')) {
                    const id = e.target.dataset.id;
                    if (confirm('Bạn có chắc muốn xóa tài nguyên này?')) {
                        db.assets = db.assets.filter(asset => asset.id != id);
                        saveData('assets');
                        renderAssets();
                    }
                }
            });

            // ======== 6. SECTION: CAPTIONS ========
            const captionForm = document.getElementById('form-add-caption');
            const captionList = document.getElementById('captions-list');

            function renderCaptions() {
                captionList.innerHTML = '';
                db.captions.forEach(caption => {
                    const card = document.createElement('div');
                    card.className = 'card';
                    card.innerHTML = `
                        <div class="card-header">
                            <span class.card-title>${caption.theme}</span>
                            <button class="btn btn-danger" data-id="${caption.id}">Xóa</button>
                        </div>
                        <div class="card-content">
                            <p style="white-space: pre-wrap; color: var(--text-primary); margin-bottom: 1rem;">${caption.text}</p>
                            <p style="font-style: italic; font-size: 0.9rem;">${caption.hashtags}</p>
                        </div>
                    `;
                    captionList.appendChild(card);
                });
            }

            captionForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const newCaption = {
                    id: Date.now(),
                    theme: document.getElementById('caption-theme').value,
                    text: document.getElementById('caption-text').value,
                    hashtags: document.getElementById('caption-hashtags').value
                };
                db.captions.push(newCaption);
                saveData('captions');
                renderCaptions();
                captionForm.reset();
            });

            captionList.addEventListener('click', (e) => {
                if (e.target.classList.contains('btn-danger')) {
                    const id = e.target.dataset.id;
                    if (confirm('Bạn có chắc muốn xóa caption này?')) {
                        db.captions = db.captions.filter(c => c.id != id);
                        saveData('captions');
                        renderCaptions();
                    }
                }
            });


            // ======== 7. SECTION: ADS MANAGER ========
            const adForm = document.getElementById('form-add-ad');
            const adsTableBody = document.getElementById('ads-table-body');

            function renderAds() {
                adsTableBody.innerHTML = '';
                let totalBudget = 0, totalRevenue = 0, totalOrders = 0;

                db.ads.forEach(ad => {
                    const budget = parseFloat(ad.budget) || 0;
                    const revenue = parseFloat(ad.revenue) || 0;
                    const orders = parseInt(ad.orders) || 0;
                    
                    totalBudget += budget;
                    totalRevenue += revenue;
                    totalOrders += orders;

                    const roas = (budget > 0) ? (revenue / budget).toFixed(2) : 'N/A';
                    const cpo = (orders > 0) ? (budget / orders).toFixed(2) : 'N/A';

                    const row = document.createElement('tr');
                    row.innerHTML = `
                        <td>${ad.campaign}</td>
                        <td>${formatCurrency(budget)}</td>
                        <td>${formatCurrency(revenue)}</td>
                        <td>${orders}</td>
                        <td>${roas}</td>
                        <td>${cpo === 'N/A' ? 'N/A' : formatCurrency(cpo)}</td>
                        <td><button class="btn btn-danger" data-id="${ad.id}">Xóa</button></td>
                    `;
                    adsTableBody.appendChild(row);
                });

                // Update summary
                document.getElementById('summary-total-budget').textContent = formatCurrency(totalBudget);
                document.getElementById('summary-total-revenue').textContent = formatCurrency(totalRevenue);
                
                const avgRoas = (totalBudget > 0) ? (totalRevenue / totalBudget).toFixed(2) : '0.00';
                document.getElementById('summary-avg-roas').textContent = avgRoas;
                
                const avgCpo = (totalOrders > 0) ? (totalBudget / totalOrders) : 0;
                document.getElementById('summary-avg-cpo').textContent = formatCurrency(avgCpo);
            }

            adForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const newAd = {
                    id: Date.now(),
                    campaign: document.getElementById('ad-campaign').value,
                    budget: document.getElementById('ad-budget').value,
                    revenue: document.getElementById('ad-revenue').value,
                    orders: document.getElementById('ad-orders').value
                };
                db.ads.push(newAd);
                saveData('ads');
                renderAds();
                adForm.reset();
            });

            adsTableBody.addEventListener('click', (e) => {
                if (e.target.classList.contains('btn-danger')) {
                    const id = e.target.dataset.id;
                    if (confirm('Bạn có chắc muốn xóa chiến dịch này?')) {
                        db.ads = db.ads.filter(ad => ad.id != id);
                        saveData('ads');
                        renderAds();
                    }
                }
            });


            // ======== 8. SECTION: NOTES & CHECKLIST ========
            const noteTextarea = document.getElementById('note-textarea');
            const checklistForm = document.getElementById('form-add-checklist-item');
            const checklistText = document.getElementById('checklist-item-text');
            const checklistList = document.getElementById('checklist-list');

            function renderNotes() {
                noteTextarea.value = db.notes.text;
            }

            function renderChecklist() {
                checklistList.innerHTML = '';
                db.notes.checklist.forEach(item => {
                    const itemDiv = document.createElement('div');
                    itemDiv.className = `checklist-item ${item.done ? 'done' : ''}`;
                    itemDiv.innerHTML = `
                        <input type="checkbox" data-id="${item.id}" ${item.done ? 'checked' : ''}>
                        <span>${item.task}</span>
                        <button class="btn btn-danger" data-id="${item.id}">Xóa</button>
                    `;
                    checklistList.appendChild(itemDiv);
                });
            }

            // Save note on blur
            noteTextarea.addEventListener('blur', () => {
                db.notes.text = noteTextarea.value;
                saveData('notes');
            });
            
            // Add checklist item
            checklistForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const task = checklistText.value;
                if (!task) return;
                
                db.notes.checklist.push({
                    id: Date.now(),
                    task: task,
                    done: false
                });
                saveData('notes');
                renderChecklist();
                checklistForm.reset();
            });
            
            // Toggle or delete checklist item
            checklistList.addEventListener('click', (e) => {
                const id = e.target.dataset.id;
                if (!id) return;

                const index = db.notes.checklist.findIndex(item => item.id == id);
                if (index === -1) return;

                if (e.target.type === 'checkbox') {
                    // Toggle done
                    db.notes.checklist[index].done = e.target.checked;
                } else if (e.target.classList.contains('btn-danger')) {
                    // Delete
                    db.notes.checklist.splice(index, 1);
                }
                
                saveData('notes');
                renderChecklist();
            });


            // ======== 9. INITIALIZE APP ========
            function initializeApp() {
                loadDatabase();
                renderIdeas();
                renderCalendar();
                renderAssets();
                renderCaptions();
                renderAds();
                renderNotes();
                renderChecklist();
                
                // Show the first section by default
                showSection('#section-ideas');
            }

            initializeApp();
        });
    </script>
</body>
</html>
