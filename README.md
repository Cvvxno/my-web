<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>My First Page</title>
    <style>
        /* 给整个页面设置背景色 */
        body {
            background-color: #f0f8ff; /* 淡蓝色背景 */
            font-family: "Microsoft YaHei", sans-serif; /* 使用微软雅黑字体 */
            max-width: 800px; /* 页面最大宽度 */
            margin: 0 auto; /* 居中显示 */
            padding: 20px; /* 内边距 */
        }

        /* 给大标题设置样式 */
        h1 {
            color: #2c3e50; /* 深灰色文字 */
            text-align: center; /* 居中对齐 */
            border-bottom: 3px solid #3498db; /* 蓝色下划线 */
            padding-bottom: 10px; /* 底部内边距 */
        }

        /* 给小标题设置样式 */
        h2 {
            color: #3498db; /* 蓝色文字 */
            margin-top: 30px; /* 上边距 */
        }

        /* 给段落设置样式 */
        p {
            color: #666; /* 灰色文字 */
            line-height: 1.6; /* 行高 */
        }

        /* 给列表设置样式 */
        ul {
            background-color: white; /* 白色背景 */
            padding: 20px 40px; /* 内边距 */
            border-radius: 10px; /* 圆角 */
            box-shadow: 0 2px 5px rgba(0,0,0,0.1); /* 阴影 */
        }

        li {
            color: #444; /* 深灰色文字 */
            margin: 10px 0; /* 上下边距 */
            cursor: pointer; /* 鼠标变成手型 */
            transition: all 0.3s; /* 动画效果 */
        }

        /* 已完成的样式 */
        li.completed {
            text-decoration: line-through; /* 删除线 */
            color: #999; /* 灰色 */
        }
        /* 鼠标悬停效果 */
        li:hover {
            padding-left: 10px; /* 向右移动 */
        }

        /* 问候语样式 */
        #greeting {
            text-align: center;
            font-size: 18px;
            color: #3498db;
            margin-bottom: 20px;
            animation: fadeIn 1s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
    </style>
</head>
<body>
    <!-- 动态问候语 -->
    <div id="greeting"></div>
    
    <!-- 搜索框（页面最上方） -->
    <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 20px; padding: 10px 15px; background: #fff; border: 2px solid #3498db; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1);">
        🔍
        <input type="text" id="searchInput" placeholder="搜索待办事项..." 
               style="flex: 1; padding: 10px; border: none; outline: none; font-size: 14px;">
        <button onclick="clearSearch()" 
                style="padding: 5px 12px; background: #95a5a6; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 13px;">
            清除
        </button>
    </div>
    
    <h1>Hello World!</h1>
    <p>This is my first web page using Trae.</p >
    <h2>关于我</h2>
    <p>我是一个编程初学者，正在学习使用trae创建网页</p >
    <p>我的目标是：学会使用编程，搭建自己的小工具</p >
    <h2>我的学习计划</h2>
    <ul>
        <li>📖HTML（网页结构）</li>
        <li>学习CSS</li>
        <li>学习JavaScript</li>
        <li>创建第一个实用工具</li>
    </ul>
    <!-- Todo List 区域 -->
    <div style="margin-top: 30px;">
        <!-- 日期选择器 -->
        <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 15px;">
            <button onclick="changeDate(-1)" 
                    style="padding: 5px 10px; background: #95a5a6; color: white; border: none; border-radius: 5px; cursor: pointer;">
                ← 前一天
            </button>
            <h2 style="margin: 0;">📅 <span id="currentDate"></span> 的待办事项</h2>
            <button onclick="changeDate(1)" 
                    style="padding: 5px 10px; background: #95a5a6; color: white; border: none; border-radius: 5px; cursor: pointer;">
                后一天 →
            </button>
            <button onclick="goToToday()" 
                    style="padding: 5px 10px; background: #27ae60; color: white; border: none; border-radius: 5px; cursor: pointer;">
                回到今天
            </button>
        </div>
        
        <!-- 输入框和按钮（仅今天可用） -->
        <div id="inputArea" style="display: flex; gap: 10px; margin-bottom: 15px;">
            <input type="text" id="todoInput" placeholder="输入待办事项..." 
                   style="flex: 1; padding: 10px; border: 2px solid #ddd; border-radius: 8px; font-size: 14px;">
            <button onclick="addTodo()" 
                    style="padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 8px; cursor: pointer; font-size: 14px;">
                添加
            </button>
        </div>
        
        <!-- 历史记录提示 -->
        <div id="historyTip" style="display: none; background: #fff3cd; padding: 10px; border-radius: 5px; margin-bottom: 15px; color: #856404;">
            💡 你正在查看历史记录，只能查看不能修改
        </div>

        <!-- 完成统计 -->
        <div id="todoStats" style="background: #e8f4fd; padding: 10px 15px; border-radius: 8px; margin-bottom: 15px; color: #2c3e50;">
            📊 今日进度：<span id="completedCount">0</span> / <span id="totalCount">0</span> 项已完成
        </div>
        <!-- 待办列表 --> 
        <ul id="todoList" style="min-height: 50px;"></ul>
    </div>
    <script>
    // 根据时间显示问候语
let now = new Date();
let hour = now.getHours();

let message = "";
if (hour >= 6 && hour < 12) {
    message = "🌞 难得看到你这么早就打开电脑，是工作日吧";
} else if (hour >= 12 && hour < 18) {
    message = "🌤️ 下午好呀，今天喝咖啡了吗";
} else if (hour >= 18 && hour < 24) {
    message = "🌙 晚上好，今天做了些什么？";
} else {
    message = "😴 又熬夜了？早点休息";
}

document.getElementById("greeting").textContent = message;

     // ========== Todo List 功能 ==========
    
    // 1. 当前查看的日期（默认为今天）
    let currentDate = new Date();
      let todoList = [];
     let searchKeyword = "";  // 搜索关键词（默认为空，表示显示全部）
    // 2. 获取日期key的函数
    function getDateKey(date) {
        return "todo_" + date.getFullYear() + "_" + (date.getMonth() + 1) + "_" + date.getDate();
    }
    
    // 3. 获取日期显示字符串
    function getDateStr(date) {
        return date.getFullYear() + "年" + (date.getMonth() + 1) + "月" + date.getDate() + "日";
    }
    
    // 4. 检查是否是今天
    function isToday(date) {
        let now = new Date();
        return date.getFullYear() === now.getFullYear() && 
               date.getMonth() === now.getMonth() && 
               date.getDate() === now.getDate();
    }
    
    // 5. 更新界面显示
    function updateUI() {
        // 更新日期显示
        document.getElementById("currentDate").textContent = getDateStr(currentDate);
        
        // 检查是否是今天
        let today = new Date();
        if (isToday(currentDate)) {
            // 是今天，显示输入区
            document.getElementById("inputArea").style.display = "flex";
            document.getElementById("historyTip").style.display = "none";
        } else {
            // 不是今天，隐藏输入区，显示历史提示
            document.getElementById("inputArea").style.display = "none";
            document.getElementById("historyTip").style.display = "block";
        }
    }
    
    // 6. 切换日期
    function changeDate(days) {
        currentDate.setDate(currentDate.getDate() + days);
        loadAndRender();
    }
    
    // 7. 回到今天
    function goToToday() {
        currentDate = new Date();
        loadAndRender();
    }
    
    // 8. 加载并渲染列表
    function loadAndRender() {
        let key = getDateKey(currentDate);
        todoList = JSON.parse(localStorage.getItem(key)) || [];
        updateUI();
        renderTodoList();
    }
    
    // 9. 渲染待办列表
    function renderTodoList() {
        let listElement = document.getElementById("todoList");
        listElement.innerHTML = "";  // 清空列表
        
        // 如果列表为空，显示提示
        if (todoList.length === 0) {
            listElement.innerHTML = "<li style='color: #999; text-align: center;'>暂无待办事项</li>";
            document.getElementById("completedCount").textContent = 0;
            document.getElementById("totalCount").textContent = 0;
            return;
        }
        
        // 根据搜索关键词过滤待办项
        let filteredList = todoList.filter(function(todo) {
            if (searchKeyword === "") {
                return true;  // 没有搜索关键词，显示全部
            }
            return todo.text.toLowerCase().includes(searchKeyword.toLowerCase());
        });
        
        // 如果有搜索关键词但没有匹配结果
        if (searchKeyword !== "" && filteredList.length === 0) {
            listElement.innerHTML = "<li style='color: #999; text-align: center;'>未找到包含 \"" + searchKeyword + "\" 的待办事项</li>";
        } else {
            // 遍历过滤后的列表，创建每个待办项
            filteredList.forEach(function(todo) {
                let index = todoList.indexOf(todo);
                
                let li = document.createElement("li");
                li.style.display = "flex";
                li.style.justifyContent = "space-between";
                li.style.alignItems = "center";
                
                let span = document.createElement("span");
                span.textContent = todo.text;
                span.style.flex = "1";
                span.style.cursor = "pointer";
                
                if (todo.completed) {
                    span.classList.add("completed");
                }
                
                span.addEventListener("click", function() {
                    if (!isToday(currentDate)) return;
                    todoList[index].completed = !todoList[index].completed;
                    saveTodoList();
                    renderTodoList();
                });
                
                let deleteBtn = document.createElement("button");
                deleteBtn.textContent = "×";
                deleteBtn.style.marginLeft = "10px";
                deleteBtn.style.padding = "2px 8px";
                deleteBtn.style.background = "#e74c3c";
                deleteBtn.style.color = "white";
                deleteBtn.style.border = "none";
                deleteBtn.style.borderRadius = "4px";
                deleteBtn.style.cursor = "pointer";
                
                if (!isToday(currentDate)) {
                    deleteBtn.style.display = "none";
                }
                
                deleteBtn.addEventListener("click", function(e) {
                    e.stopPropagation();
                    todoList.splice(index, 1);
                    saveTodoList();
                    renderTodoList();
                });
                
                li.appendChild(span);
                li.appendChild(deleteBtn);
                listElement.appendChild(li);
            });
        }
        
        // 更新完成统计
        let completedCount = todoList.filter(t => t.completed).length;
        document.getElementById("completedCount").textContent = completedCount;
        document.getElementById("totalCount").textContent = todoList.length;
    }
    
    // 10. 保存待办列表
    function saveTodoList() {
        let key = getDateKey(currentDate);
        localStorage.setItem(key, JSON.stringify(todoList));
    }
    
    // 11. 添加待办事项（仅今天可用）
    function addTodo() {
        if (!isToday(currentDate)) return;  // 历史记录不允许添加
        
        let input = document.getElementById("todoInput");
        let text = input.value.trim();
        
        if (text) {
            todoList.push({ text: text, completed: false });
            saveTodoList();
            renderTodoList();
            input.value = "";
        }
    }
    
    // 12. 键盘快捷键：按回车键快速添加
    document.getElementById("todoInput").addEventListener("keydown", function(e) {
        // 如果正在用输入法打字（比如中文），回车键交给输入法用，不触发添加
        if (e.isComposing || e.keyCode === 229) {
            return;
        }
        // 只有不是输入法状态下按回车，才添加待办
        if (e.key === "Enter") {
            addTodo();
        }
    });
    
    // 13. 搜索功能：输入时实时筛选
    document.getElementById("searchInput").addEventListener("input", function(e) {
        searchKeyword = e.target.value.trim();  // 获取搜索关键词并去除空格
        renderTodoList();  // 重新渲染列表
    });
    
    // 14. 清除搜索
    function clearSearch() {
        document.getElementById("searchInput").value = "";  // 清空搜索框
        searchKeyword = "";  // 重置关键词
        renderTodoList();  // 重新渲染列表
    }
    
    // 15. 页面加载时初始化
    loadAndRender();
    </script>

</body>
</html>
