# factory-dashboard
factory-dashboard
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Factory Dashboard</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f6f9;
            margin: 0;
            padding: 20px;
            color: #333;
        }
        .container {
            max-width: 1300px;
            margin: 0 auto;
        }
        h1 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 30px;
        }
        .card {
            background: #fff;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin-bottom: 25px;
        }
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }
        .form-group {
            display: flex;
            flex-direction: column;
        }
        .form-group label {
            margin-bottom: 5px;
            font-weight: 600;
            font-size: 14px;
            color: #555;
        }
        .form-group input, .form-group select {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
        }
        .btn-group {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            font-size: 14px;
            transition: background 0.2s;
        }
        .btn-primary { background-color: #3498db; color: white; }
        .btn-primary:hover { background-color: #2980b9; }
        .btn-success { background-color: #2ecc71; color: white; }
        .btn-success:hover { background-color: #27ae60; }
        .btn-danger { background-color: #e74c3c; color: white; }
        .btn-danger:hover { background-color: #c0392b; }
        .btn-warning { background-color: #f39c12; color: white; }
        .btn-warning:hover { background-color: #d35400; }
        .btn-secondary { background-color: #95a5a6; color: white; }
        .btn-secondary:hover { background-color: #7f8c8d; }
        .btn-purple { background-color: #9b59b6; color: white; }
        .btn-purple:hover { background-color: #8e44ad; }
        .btn-dark { background-color: #34495e; color: white; }
        .btn-dark:hover { background-color: #2c3e50; }
        
        .search-box {
            margin-bottom: 15px;
            display: flex;
            gap: 10px;
        }
        .search-box input {
            flex: 1;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        th {
            background-color: #34495e;
            color: white;
            font-weight: 600;
        }
        tr:hover { background-color: #f9f9f9; }
        .action-btns {
            display: flex;
            gap: 5px;
        }
        .action-btns .btn {
            padding: 5px 10px;
            font-size: 12px;
        }

        .pagination-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }
        .pagination-info {
            font-size: 14px;
            color: #666;
        }
        .pagination-buttons {
            display: flex;
            gap: 5px;
            align-items: center;
        }
        .pagination-buttons .btn {
            padding: 6px 12px;
            font-size: 13px;
        }
        .pagination-buttons .btn:disabled {
            background-color: #bdc3c7;
            cursor: not-allowed;
        }
        .page-num {
            font-weight: bold;
            padding: 0 10px;
            font-size: 14px;
        }

        .archive-banner {
            background-color: #ffeaa7;
            padding: 12px;
            border-radius: 6px;
            margin-bottom: 15px;
            display: none;
            justify-content: space-between;
            align-items: center;
            border-left: 5px solid #fdcb6e;
            font-weight: bold;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background: white;
            padding: 25px;
            border-radius: 8px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #eee;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }
        .archive-list {
            max-height: 250px;
            overflow-y: auto;
            margin-bottom: 15px;
        }
        .archive-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            border-bottom: 1px solid #f1f1f1;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>🏭 Factory Dashboard</h1>
    
    <!-- ฟอร์มกรอกข้อมูล -->
    <div class="card" id="formCard">
        <form id="jobForm">
            <input type="hidden" id="editIndex" value="-1">
            <div class="form-grid">
                <div class="form-group">
                    <label for="company">บริษัท <span style="color:red">*</span></label>
                    <input type="text" id="company" list="companyOptions" required>
                    <datalist id="companyOptions"></datalist>
                </div>
                <div class="form-group">
                    <label for="partName">ชื่อชิ้นงาน <span style="color:red">*</span></label>
                    <input type="text" id="partName" list="partNameOptions" required>
                    <datalist id="partNameOptions"></datalist>
                </div>
                <div class="form-group">
                    <label for="jobNo">เลขใบสั่งงาน <span style="color:red">*</span></label>
                    <input type="text" id="jobNo" required>
                </div>
                <div class="form-group">
                    <label for="prodNo">เลขใบสั่งผลิต</label>
                    <input type="text" id="prodNo">
                </div>
                <div class="form-group">
                    <label for="quantity">จำนวนชิ้นงาน</label>
                    <input type="number" id="quantity" min="0" placeholder="0">
                </div>
                <div class="form-group">
                    <label for="receiveDate">วันที่รับงาน</label>
                    <input type="date" id="receiveDate">
                </div>
                <div class="form-group">
                    <label for="dueDate">กำหนดส่งมอบ</label>
                    <input type="date" id="dueDate">
                </div>
                <div class="form-group">
                    <label for="machine">เครื่องจักร</label>
                    <input type="text" id="machine">
                </div>
            </div>
            
            <div class="btn-group" style="justify-content: space-between; width: 100%;">
                <div class="btn-group">
                    <button type="submit" class="btn btn-primary" id="submitBtn">บันทึกข้อมูล</button>
                    <button type="button" class="btn btn-success" id="saveAsNewBtn" style="display:none;" onclick="saveAsNewJob()">บันทึกข้อมูลใหม่</button>
                    <button type="button" class="btn btn-danger" id="cancelBtn" style="display:none;" onclick="resetForm()">ยกเลิกการแก้ไข</button>
                </div>
                <div class="btn-group">
                    <button type="button" class="btn btn-purple" onclick="openArchiveModal()">📦 คลังข้อมูลเก่า</button>
                    <button type="button" class="btn btn-dark" onclick="triggerArchiveWithAuth()">🧹 ล้างข้อมูลเก่าเข้าคลัง</button>
                </div>
            </div>
        </form>
    </div>

    <div class="archive-banner" id="archiveBanner">
        <span id="archiveBannerText">⚠️ คุณกำลังดูประวัติข้อมูลเก่า (โหมดอ่านอย่างเดียว ไม่สามารถแก้ไขได้)</span>
        <button class="btn btn-primary" onclick="exitArchiveMode()">กลับสู่หน้าปัจจุบัน</button>
    </div>

    <!-- ตารางแสดงผลและระบบค้นหา -->
    <div class="card">
        <div class="search-box">
            <input type="text" id="searchInput" placeholder="🔍 พิมพ์เพื่อค้นหา (บริษัท, เลขใบสั่งงาน, ชื่อชิ้นงาน, เครื่องจักร)..." oninput="handleSearch()">
        </div>
        <div style="overflow-x: auto;">
            <table>
                <thead>
                    <tr>
                        <th>บริษัท</th>
                        <th>ชื่อชิ้นงาน</th>
                        <th>เลขใบสั่งงาน</th>
                        <th>เลขใบสั่งผลิต</th>
                        <th>จำนวน</th>
                        <th>วันที่รับงาน</th>
                        <th>กำหนดส่งมอบ</th>
                        <th>เครื่องจักร</th>
                        <th id="actionHeader">จัดการข้อมูล</th>
                    </tr>
                </thead>
                <tbody id="jobTableBody">
                    <!-- ข้อมูลจะแสดงตรงนี้ -->
                </tbody>
            </table>
        </div>

        <div class="pagination-container">
            <div class="pagination-info" id="paginationInfo">
                กำลังแสดงรายการที่ 0 - 0 จากทั้งหมด 0 รายการ
            </div>
            <div class="pagination-buttons">
                <button class="btn btn-secondary" id="prevBtn" onclick="changePage(-1)">◀ ย้อนกลับ</button>
                <span class="page-num" id="pageDisplay">หน้า 1 / 1</span>
                <button class="btn btn-secondary" id="nextBtn" onclick="changePage(1)">ถัดไป ▶</button>
            </div>
        </div>
    </div>
</div>

<!-- ป๊อปอัปดูคลังประวัติเก่า -->
<div class="modal" id="archiveModal">
    <div class="modal-content">
        <div class="modal-header">
            <h3 style="margin:0;">📦 คลังประวัติข้อมูลเก่า</h3>
            <button class="btn btn-danger" style="padding: 5px 10px;" onclick="closeArchiveModal()">X</button>
        </div>
        <div class="archive-list" id="archiveListContainer">
            <!-- รายชื่อไฟล์คลังสำรองจะถูกแสดงที่นี่ -->
        </div>
        <div style="text-align: right;">
            <button class="btn btn-secondary" onclick="closeArchiveModal()">ปิดหน้าต่าง</button>
        </div>
    </div>
</div>

<script>
    // 🔑 เปลี่ยนรหัสผ่านแอดมินเป็นรหัสใหม่เรียบร้อยครับ
    const ADMIN_PASSWORD = "STPM123";

    let jobs = JSON.parse(localStorage.getItem('factoryJobs')) || [];
    let archivedBatches = JSON.parse(localStorage.getItem('factoryArchivedBatches')) || [];
    
    let isArchiveMode = false;
    let currentDisplayJobs = [];
    
    let currentPage = 1;
    const rowsPerPage = 30;
    let filteredJobs = [];

    const jobForm = document.getElementById('jobForm');
    const submitBtn = document.getElementById('submitBtn');
    const cancelBtn = document.getElementById('cancelBtn');
    const saveAsNewBtn = document.getElementById('saveAsNewBtn');
    const editIndexInput = document.getElementById('editIndex');
    const searchInput = document.getElementById('searchInput');

    function getFormData() {
        return {
            company: document.getElementById('company').value.trim(),
            partName: document.getElementById('partName').value.trim(),
            jobNo: document.getElementById('jobNo').value.trim(),
            prodNo: document.getElementById('prodNo').value.trim(),
            quantity: document.getElementById('quantity').value,
            receiveDate: document.getElementById('receiveDate').value,
            dueDate: document.getElementById('dueDate').value,
            machine: document.getElementById('machine').value.trim()
        };
    }

    function validateForm(data) {
        if (!data.company || !data.partName || !data.jobNo) {
            alert('กรุณากรอกข้อมูลในช่องที่มีเครื่องหมาย * ให้ครบถ้วน');
            return false;
        }
        return true;
    }

    function updateDataLists() {
        const companyDataList = document.getElementById('companyOptions');
        const partNameDataList = document.getElementById('partNameOptions');
        
        const targetJobs = isArchiveMode ? currentDisplayJobs : jobs;
        const companies = [...new Set(targetJobs.map(job => job.company).filter(Boolean))];
        const partNames = [...new Set(targetJobs.map(job => job.partName).filter(Boolean))];
        
        companyDataList.innerHTML = '';
        companies.forEach(comp => {
            const option = document.createElement('option');
            option.value = comp;
            companyDataList.appendChild(option);
        });
        
        partNameDataList.innerHTML = '';
        partNames.forEach(part => {
            const option = document.createElement('option');
            option.value = part;
            partNameDataList.appendChild(option);
        });
    }

    jobForm.addEventListener('submit', function(e) {
        e.preventDefault();
        if(isArchiveMode) return;
        
        const index = parseInt(editIndexInput.value);
        const jobData = getFormData();

        if (!validateForm(jobData)) return;

        if (index === -1) {
            jobs.push(jobData);
        } else {
            jobs[index] = jobData;
        }

        saveToLocalStorage();
        currentDisplayJobs = [...jobs];
        applyFilterAndRender();
        resetForm();
    });

    function saveAsNewJob() {
        if(isArchiveMode) return;
        const jobData = getFormData();
        if (!validateForm(jobData)) return;

        jobs.push(jobData);
        saveToLocalStorage();
        currentDisplayJobs = [...jobs];
        applyFilterAndRender();
        resetForm();
    }

    function saveToLocalStorage() {
        localStorage.setItem('factoryJobs', JSON.stringify(jobs));
        updateDataLists();
    }

    function applyFilterAndRender() {
        const keyword = searchInput.value.toLowerCase().trim();

        filteredJobs = currentDisplayJobs.map((job, index) => ({ ...job, originalIndex: index }))
        .filter(job => {
            const matchCompany = (job.company || '').toLowerCase().includes(keyword);
            const matchJobNo = (job.jobNo || '').toLowerCase().includes(keyword);
            const matchPartName = (job.partName || '').toLowerCase().includes(keyword);
            const matchMachine = (job.machine || '').toLowerCase().includes(keyword);
            return !keyword || matchCompany || matchJobNo || matchPartName || matchMachine;
        });

        renderTable();
    }

    function handleSearch() {
        currentPage = 1;
        applyFilterAndRender();
    }

    function renderTable() {
        const tableBody = document.getElementById('jobTableBody');
        tableBody.innerHTML = '';
        
        const totalItems = filteredJobs.length;
        const totalPages = Math.ceil(totalItems / rowsPerPage) || 1;

        if (currentPage > totalPages) currentPage = totalPages;

        const startIndex = (currentPage - 1) * rowsPerPage;
        const endIndex = Math.min(startIndex + rowsPerPage, totalItems);
        
        const pageItems = filteredJobs.slice(startIndex, startIndex + rowsPerPage);

        pageItems.forEach((job) => {
            const tr = document.createElement('tr');
            
            const actionColumn = isArchiveMode 
                ? `<td style="color:#95a5a6; font-style:italic;">อ่านอย่างเดียว</td>`
                : `<td class="action-btns">
                    <button class="btn btn-warning" onclick="editJob(${job.originalIndex})">แก้ไข</button>
                    <button class="btn btn-danger" onclick="deleteJob(${job.originalIndex})">ลบ</button>
                   </td>`;

            tr.innerHTML = `
                <td>${job.company}</td>
                <td>${job.partName}</td>
                <td>${job.jobNo}</td>
                <td>${job.prodNo || '-'}</td>
                <td>${job.quantity ? Number(job.quantity).toLocaleString() : '-'}</td>
                <td>${job.receiveDate || '-'}</td>
                <td>${job.dueDate || '-'}</td>
                <td>${job.machine || '-'}</td>
                ${actionColumn}
            `;
            tableBody.appendChild(tr);
        });
        
        if (tableBody.innerHTML === '') {
            tableBody.innerHTML = `<tr><td colspan="9" style="text-align:center; color:#999;">ไม่พบข้อมูลที่ค้นหา</td></tr>`;
        }

        document.getElementById('paginationInfo').innerText = totalItems > 0 
            ? `กำลังแสดงรายการที่ ${startIndex + 1} - ${endIndex} จากทั้งหมด ${totalItems} รายการ`
            : `กำลังแสดงรายการที่ 0 - 0 จากทั้งหมด 0 รายการ`;

        document.getElementById('pageDisplay').innerText = `หน้า ${currentPage} / ${totalPages}`;
        document.getElementById('prevBtn').disabled = currentPage === 1;
        document.getElementById('nextBtn').disabled = currentPage === totalPages;
    }

    function changePage(direction) {
        currentPage += direction;
        renderTable();
        window.scrollTo({ top: document.querySelector('table').offsetTop - 50, behavior: 'smooth' });
    }

    function editJob(index) {
        if(isArchiveMode) return;
        const job = jobs[index];
        document.getElementById('company').value = job.company;
        document.getElementById('partName').value = job.partName;
        document.getElementById('jobNo').value = job.jobNo;
        document.getElementById('prodNo').value = job.prodNo || '';
        document.getElementById('quantity').value = job.quantity || '';
        document.getElementById('receiveDate').value = job.receiveDate;
        document.getElementById('dueDate').value = job.dueDate;
        document.getElementById('machine').value = job.machine;
        
        editIndexInput.value = index;
        
        submitBtn.innerText = "อัปเดตข้อมูล";
        submitBtn.className = "btn btn-warning";
        
        saveAsNewBtn.style.display = "inline-block";
        cancelBtn.style.display = "inline-block";
        
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function deleteJob(index) {
        if(isArchiveMode) return;
        if (confirm('คุณแน่ใจหรือไม่ว่าต้องการลบข้อมูลใบสั่งงานนี้?')) {
            const currentEditIndex = parseInt(editIndexInput.value);
            
            jobs.splice(index, 1);
            saveToLocalStorage();
            currentDisplayJobs = [...jobs];
            
            if (currentEditIndex === index || currentEditIndex > index) {
                resetForm();
            } else if (currentEditIndex !== -1) {
                editIndexInput.value = currentEditIndex - 1;
            }
            
            applyFilterAndRender();
        }
    }

    function resetForm() {
        jobForm.reset();
        editIndexInput.value = "-1";
        submitBtn.innerText = "บันทึกข้อมูล";
        submitBtn.className = "btn btn-primary";
        
        saveAsNewBtn.style.display = "n