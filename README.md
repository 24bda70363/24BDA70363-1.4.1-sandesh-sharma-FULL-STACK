# 24BDA70363-1.4.1-sandesh-sharma-FULL-STACK
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Content Calendar</title>
    <style>
        :root {
            --primary: #4F46E5;
            --bg: #F9FAFB;
            --surface: #FFFFFF;
            --border: #E5E7EB;
            --text-main: #111827;
            --text-muted: #6B7280;
            
            /* Platform Colors */
            --plat-twitter: #0EA5E9;
            --plat-linkedin: #2563EB;
            --plat-instagram: #E11D48;
            --plat-blog: #D97706;
        }

        * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
        
        body {
            background-color: var(--bg);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .calendar-container {
            background: var(--surface);
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            width: 100%;
            max-width: 1000px;
            overflow: hidden;
            border: 1px solid var(--border);
        }

        /* Header Controls */
        .calendar-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 24px;
            border-bottom: 1px solid var(--border);
        }
        .calendar-header h2 { margin: 0; font-size: 1.5rem; }
        .controls button {
            background: white; border: 1px solid var(--border);
            padding: 8px 12px; border-radius: 6px; cursor: pointer;
            font-weight: 600; color: var(--text-main);
        }
        .controls button:hover { background: var(--bg); }

        /* Calendar Grid */
        .weekdays {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            text-align: center;
            font-weight: 600;
            font-size: 0.85rem;
            color: var(--text-muted);
            padding: 10px 0;
            background: #F3F4F6;
            border-bottom: 1px solid var(--border);
        }
        .days-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            grid-auto-rows: minmax(100px, auto);
        }
        .day-cell {
            border-right: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
            padding: 8px;
            cursor: pointer;
            transition: background 0.2s;
        }
        .day-cell:nth-child(7n) { border-right: none; }
        .day-cell:hover { background: #EEF2FF; }
        .day-cell.empty { background: #F9FAFB; cursor: default; }
        .day-number {
            font-weight: bold;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 5px;
            display: block;
        }

        /* Post Chips */
        .post-chip {
            font-size: 0.75rem;
            padding: 4px 6px;
            border-radius: 4px;
            margin-bottom: 4px;
            color: white;
            font-weight: 600;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .platform-twitter { background-color: var(--plat-twitter); }
        .platform-linkedin { background-color: var(--plat-linkedin); }
        .platform-instagram { background-color: var(--plat-instagram); }
        .platform-blog { background-color: var(--plat-blog); }

        /* Modal / Form */
        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5);
            display: flex; justify-content: center; align-items: center;
            opacity: 0; pointer-events: none; transition: 0.2s;
        }
        .modal-overlay.active { opacity: 1; pointer-events: auto; }
        
        .modal {
            background: white; padding: 24px; border-radius: 8px;
            width: 100%; max-width: 400px; box-shadow: 0 20px 25px rgba(0,0,0,0.1);
        }
        .modal h3 { margin-top: 0; margin-bottom: 20px; }
        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 5px; }
        .form-group input, .form-group select {
            width: 100%; padding: 8px; border: 1px solid var(--border); border-radius: 6px;
        }
        .modal-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 20px; }
        .btn { padding: 8px 16px; border: none; border-radius: 6px; font-weight: 600; cursor: pointer; }
        .btn-cancel { background: white; border: 1px solid var(--border); }
        .btn-save { background: var(--primary); color: white; }
        .btn-delete { background: var(--plat-instagram); color: white; margin-right: auto; display: none; }

    </style>
</head>
<body>

<div class="calendar-container">
    <div class="calendar-header">
        <h2 id="month-year-display">August 2026</h2>
        <div class="controls">
            <button onclick="changeMonth(-1)">&#8592; Prev</button>
            <button onclick="changeMonth(1)">Next &#8594;</button>
        </div>
    </div>
    
    <div class="weekdays">
        <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
    </div>
    
    <div class="days-grid" id="calendar-grid">
        <!-- Javascript will inject days here -->
    </div>
</div>

<!-- Add/Edit Post Modal -->
<div class="modal-overlay" id="post-modal">
    <div class="modal">
        <h3 id="modal-title">Schedule Post</h3>
        <input type="hidden" id="post-id">
        <input type="hidden" id="post-date">
        
        <div class="form-group">
            <label>Content Title</label>
            <input type="text" id="post-title" placeholder="e.g., Q3 Launch Announcement">
        </div>
        
        <div class="form-group">
            <label>Platform</label>
            <select id="post-platform">
                <option value="twitter">X / Twitter</option>
                <option value="linkedin">LinkedIn</option>
                <option value="instagram">Instagram</option>
                <option value="blog">Company Blog</option>
            </select>
        </div>
        
        <div class="modal-actions">
            <button class="btn btn-delete" id="delete-btn" onclick="deletePost()">Delete</button>
            <button class="btn btn-cancel" onclick="closeModal()">Cancel</button>
            <button class="btn btn-save" onclick="savePost()">Save Post</button>
        </div>
    </div>
</div>

<script>
    // --- STATE MANAGEMENT ---
    let currentDate = new Date(2026, 7, 1); // Starting at August 2026 for demo purposes
    let posts = JSON.parse(localStorage.getItem('calendar_posts')) || [];

    const monthNames = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];

    // --- CALENDAR RENDERING ---
    function renderCalendar() {
        const grid = document.getElementById('calendar-grid');
        grid.innerHTML = ''; // Clear previous

        const year = currentDate.getFullYear();
        const month = currentDate.getMonth();
        
        document.getElementById('month-year-display').innerText = `${monthNames[month]} ${year}`;

        // Get first day of month (0 = Sun, 1 = Mon...) and total days in month
        const firstDayIndex = new Date(year, month, 1).getDay();
        const daysInMonth = new Date(year, month + 1, 0).getDate();

        // 1. Fill empty slots before the 1st of the month
        for (let i = 0; i < firstDayIndex; i++) {
            const emptyCell = document.createElement('div');
            emptyCell.classList.add('day-cell', 'empty');
            grid.appendChild(emptyCell);
        }

        // 2. Generate actual days
        for (let day = 1; day <= daysInMonth; day++) {
            const cell = document.createElement('div');
            cell.classList.add('day-cell');
            
            // Format date string as YYYY-MM-DD for easy mapping
            const dateString = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
            
            cell.innerHTML = `<span class="day-number">${day}</span>`;
            
            // Allow clicking the cell to add a post to this date
            cell.onclick = (e) => {
                if(e.target.classList.contains('post-chip')) return; // Prevent triggering if clicking a post
                openModal(dateString);
            };

            // 3. Find and inject posts for this specific day
            const daysPosts = posts.filter(p => p.date === dateString);
            daysPosts.forEach(post => {
                const chip = document.createElement('div');
                chip.classList.add('post-chip', `platform-${post.platform}`);
                chip.innerText = post.title;
                
                // Allow clicking the chip to edit it
                chip.onclick = () => openEditModal(post.id);
                cell.appendChild(chip);
            });

            grid.appendChild(cell);
        }
    }

    function changeMonth(direction) {
        currentDate.setMonth(currentDate.getMonth() + direction);
        renderCalendar();
    }

    // --- MODAL & CRUD LOGIC (Create, Read, Update, Delete) ---
    function openModal(dateString) {
        document.getElementById('modal-title').innerText = "Schedule Post";
        document.getElementById('post-date').value = dateString;
        document.getElementById('post-title').value = '';
        document.getElementById('post-id').value = '';
        document.getElementById('delete-btn').style.display = 'none';
        
        document.getElementById('post-modal').classList.add('active');
    }

    function openEditModal(postId) {
        const post = posts.find(p => p.id === postId);
        if(!post) return;

        document.getElementById('modal-title').innerText = "Edit Post";
        document.getElementById('post-id').value = post.id;
        document.getElementById('post-date').value = post.date;
        document.getElementById('post-title').value = post.title;
        document.getElementById('post-platform').value = post.platform;
        
        document.getElementById('delete-btn').style.display = 'block'; // Show delete button for existing posts
        document.getElementById('post-modal').classList.add('active');
    }

    function closeModal() {
        document.getElementById('post-modal').classList.remove('active');
    }

    function savePost() {
        const id = document.getElementById('post-id').value;
        const date = document.getElementById('post-date').value;
        const title = document.getElementById('post-title').value;
        const platform = document.getElementById('post-platform').value;

        if (!title) return alert("Please enter a title");

        if (id) {
            // Update existing post
            const index = posts.findIndex(p => p.id == id);
            posts[index] = { id: parseInt(id), date, title, platform };
        } else {
            // Create new post (Generate random ID)
            posts.push({ id: Date.now(), date, title, platform });
        }

        saveAndRender();
        closeModal();
    }

    function deletePost() {
        const id = document.getElementById('post-id').value;
        posts = posts.filter(p => p.id != id);
        saveAndRender();
        closeModal();
    }

    function saveAndRender() {
        localStorage.setItem('calendar_posts', JSON.stringify(posts));
        renderCalendar();
    }

    // Initialize calendar on page load
    window.onload = () => {
        // Add a sample post if local storage is completely empty, just to show how it looks
        if(posts.length === 0) {
            posts.push({ id: 1, date: "2026-08-05", title: "Product Launch", platform: "twitter" });
            posts.push({ id: 2, date: "2026-08-12", title: "Culture Video", platform: "linkedin" });
            posts.push({ id: 3, date: "2026-08-12", title: "Behind the Scenes", platform: "instagram" });
            saveAndRender();
        } else {
            renderCalendar();
        }
    };
</script>
</body>
</html>
