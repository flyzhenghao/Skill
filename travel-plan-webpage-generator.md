# 旅行计划网页生成器 Skill

## 概述

此 Skill 用于生成精美的旅行计划网页，包含地点卡片信息、Google Maps 链接、版本更新追踪等功能。

## 功能特性

### 1. 共享相册横幅
- 在页面顶部添加醒目的共享相册入口
- 提供 Google Photos 或其他云相册链接
- 提醒参与者上传照片和视频
- 使用渐变色背景和脉冲动画吸引注意

### 2. 地点卡片系统
- 每个地点显示为可点击的卡片/链接
- 点击后跳转到 Google Maps 对应位置
- 悬停显示地点图片和描述的 Tooltip

### 3. Google Maps 集成
```html
<!-- 推荐：使用 search API 路径（兼容性最好） -->
<a href="https://www.google.com/maps/search/?api=1&query=地点名称+城市+国家" 
   target="_blank" 
   class="location-link"
   data-tooltip="地点描述信息"
   data-image="https://example.com/image.jpg">
    地点名称 <span class="icon">📍</span>
</a>

<!-- 备选：使用 place 路径（仅适用于知名地标） -->
<a href="https://www.google.com/maps/place/Whangarei,+New+Zealand" 
   target="_blank" 
   class="location-link">
    地点名称 <span class="icon">📍</span>
</a>
```

**重要**：`search/?api=1&query=` 格式兼容性最好，特别是对于超市、商店等非知名地标。

### 4. 版本控制
- 在页脚显示版本号和更新日期
- 格式：`版本 X.X | 更新于 YYYY-MM-DD`

### 5. 多语言支持（可选）
- 支持中英文切换
- 使用 `data-zh` 和 `data-en` 属性存储翻译

## 网页结构模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>旅行计划名称</title>
    <style>
        /* 基础样式 */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        .container { max-width: 900px; margin: 0 auto; }
        
        /* 头部样式 */
        header {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            margin-bottom: 30px;
        }
        h1 { color: #333; margin-bottom: 10px; }
        .subtitle { color: #666; }
        
        /* 行程段落样式 */
        .trip-section {
            background: white;
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 25px;
        }
        .section-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 15px 20px;
            border-radius: 12px;
            margin-bottom: 20px;
        }
        .section-title { font-size: 1.3em; margin-bottom: 10px; }
        .section-info { display: flex; gap: 20px; flex-wrap: wrap; }
        .info-item { display: flex; align-items: center; gap: 8px; }
        
        /* 每日卡片样式 */
        .day-card {
            background: linear-gradient(to right, #f8f9ff, #ffffff);
            border-left: 4px solid #667eea;
            border-radius: 0 12px 12px 0;
            padding: 20px;
            margin-bottom: 20px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .day-card:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.2);
        }
        .day-header { display: flex; align-items: center; gap: 15px; margin-bottom: 15px; }
        .day-number {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }
        .day-title { font-size: 1.1em; color: #333; }
        
        /* 活动样式 */
        .activity { margin-bottom: 15px; }
        .activity h4 {
            color: #667eea;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .activity ul { list-style: none; padding-left: 20px; }
        .activity li {
            padding: 5px 0;
            position: relative;
            padding-left: 20px;
        }
        .activity li::before {
            content: "•";
            color: #667eea;
            position: absolute;
            left: 0;
            font-weight: bold;
        }
        
        /* 地点链接样式 */
        .location-link {
            color: #667eea;
            text-decoration: none;
            font-weight: 600;
            border-bottom: 2px dotted #667eea;
            transition: all 0.3s ease;
            cursor: pointer;
        }
        .location-link:hover {
            color: #764ba2;
            border-bottom-color: #764ba2;
        }
        .location-link .icon {
            margin-left: 4px;
            font-size: 0.85em;
            opacity: 0.7;
        }
        
        /* Tooltip 样式 */
        .custom-tooltip {
            position: fixed;
            background: white;
            border-radius: 12px;
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.25);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
            z-index: 1000;
            max-width: 300px;
            overflow: hidden;
        }
        .custom-tooltip.show { opacity: 1; }
        .tooltip-image {
            width: 100%;
            height: 150px;
            object-fit: cover;
        }
        .tooltip-content { padding: 15px; }
        .tooltip-title {
            font-weight: bold;
            color: #333;
            margin-bottom: 8px;
        }
        .tooltip-description { color: #666; font-size: 0.9em; }
        /* 手机端触摸提示 */
        .tooltip-hint {
            color: #667eea;
            font-size: 0.8em;
            margin-top: 8px;
            padding-top: 8px;
            border-top: 1px dashed #e0e0e0;
            display: none;
        }
        .custom-tooltip.touch-mode .tooltip-hint {
            display: block;
        }
        .custom-tooltip.touch-mode {
            cursor: pointer;
            pointer-events: auto;
        }

        /* 共享相册横幅样式 */
        .photo-share-banner {
            background: linear-gradient(135deg, #ff6b6b 0%, #ff8e53 100%);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 30px;
            text-align: center;
            box-shadow: 0 8px 30px rgba(255, 107, 107, 0.3);
            animation: pulse 2s ease-in-out infinite;
        }
        @keyframes pulse {
            0%, 100% {
                box-shadow: 0 8px 30px rgba(255, 107, 107, 0.3);
            }
            50% {
                box-shadow: 0 8px 40px rgba(255, 107, 107, 0.5);
            }
        }
        .photo-share-banner h2 {
            color: white;
            margin-bottom: 15px;
            font-size: 1.5em;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        .photo-share-banner p {
            color: white;
            font-size: 1em;
            margin-bottom: 20px;
            opacity: 0.95;
        }
        .photo-share-button {
            display: inline-block;
            background: white;
            color: #ff6b6b;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1em;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }
        .photo-share-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 25px rgba(0, 0, 0, 0.3);
            background: #fff5f5;
        }

        /* 待办事项样式 */
        .todo-section {
            background: linear-gradient(135deg, #fff5f5 0%, #fff0f0 100%);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 25px;
        }
        .todo-section h2 {
            color: #e53e3e;
            margin-bottom: 20px;
            text-align: center;
        }
        .todo-item {
            background: white;
            padding: 15px;
            border-radius: 12px;
            margin-bottom: 15px;
        }
        .todo-item h3 { color: #e53e3e; margin-bottom: 10px; }
        
        /* 页脚样式 */
        footer {
            text-align: center;
            color: white;
            padding: 30px;
            opacity: 0.9;
        }
        .footer-emoji { font-size: 2em; margin-bottom: 15px; }
        
        /* 响应式设计 */
        @media (max-width: 768px) {
            body { padding: 10px; }
            h1 { font-size: 1.5em; }
            .section-info { flex-direction: column; gap: 10px; }
            .day-card { padding: 15px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🎄 旅行计划标题</h1>
            <p class="subtitle">旅行日期范围</p>
        </header>

        <!-- 共享相册横幅 -->
        <section class="photo-share-banner">
            <h2>📸 共享相册 📷</h2>
            <p>记录我们的美好时光！欢迎大家上传照片和视频到共享相册</p>
            <a href="https://photos.app.goo.gl/你的相册链接"
               target="_blank"
               class="photo-share-button">
                🌟 点击上传照片/视频 🌟
            </a>
        </section>

        <!-- 行程段落 -->
        <section class="trip-section">
            <div class="section-header">
                <h2 class="section-title">🗺️ 第一段：目的地名称</h2>
                <div class="section-info">
                    <div class="info-item">
                        <span>📅</span>
                        <span><strong>时间：</strong>日期范围</span>
                    </div>
                    <div class="info-item">
                        <span>🚗</span>
                        <span><strong>路线：</strong>起点 -> 终点</span>
                    </div>
                    <div class="info-item">
                        <span>⭐</span>
                        <span><strong>亮点：</strong>主要特色</span>
                    </div>
                </div>
            </div>
            
            <!-- 每日卡片 -->
            <div class="day-card">
                <div class="day-header">
                    <div class="day-number">D1</div>
                    <div class="day-title">日期 - 当日主题</div>
                </div>
                <div class="activity">
                    <h4>🌅 上午</h4>
                    <ul>
                        <li>活动描述</li>
                        <li>前往 
                            <a href="https://www.google.com/maps/search/?api=1&query=地点名称" 
                               target="_blank" 
                               class="location-link"
                               data-description="地点描述"
                               data-image="图片URL">
                                地点名称 <span class="icon">📍</span>
                            </a>
                        </li>
                    </ul>
                </div>
                <div class="activity">
                    <h4>🌆 下午</h4>
                    <ul>
                        <li>下午活动</li>
                    </ul>
                </div>
                <div class="activity">
                    <h4>🌙 晚上</h4>
                    <ul>
                        <li>晚间安排</li>
                    </ul>
                </div>
            </div>
            <!-- 更多每日卡片... -->
        </section>
        
        <!-- 待办事项 -->
        <section class="todo-section">
            <h2>📝 待办事项</h2>
            <div class="todo-item">
                <h3>🏨 住宿预订</h3>
                <ul>
                    <li>住宿信息</li>
                </ul>
            </div>
            <div class="todo-item">
                <h3>🎫 活动预订</h3>
                <ul>
                    <li>需预订的活动</li>
                </ul>
            </div>
        </section>
        
        <footer>
            <div class="footer-emoji">🎄 ✈️ 🏖️ 🎆</div>
            <p>祝旅途愉快！</p>
            <p style="margin-top: 20px; font-size: 0.85em; opacity: 0.6;">
                版本 1.0 | 更新于 2024-12-01
            </p>
        </footer>
    </div>
    
    <!-- Tooltip 容器 -->
    <div id="customTooltip" class="custom-tooltip">
        <img class="tooltip-image" src="" alt="">
        <div class="tooltip-content">
            <div class="tooltip-title"></div>
            <div class="tooltip-description"></div>
            <div class="tooltip-hint">👆 再次点击跳转到地图</div>
        </div>
    </div>
    
    <script>
        // Tooltip 功能（支持桌面端和触摸设备）
        const tooltip = document.getElementById('customTooltip');
        const tooltipImage = tooltip.querySelector('.tooltip-image');
        const tooltipTitle = tooltip.querySelector('.tooltip-title');
        const tooltipDescription = tooltip.querySelector('.tooltip-description');
        
        // 检测是否为触摸设备
        const isTouchDevice = 'ontouchstart' in window || navigator.maxTouchPoints > 0;
        
        // 当前激活的链接（用于触摸设备的两次点击逻辑）
        let currentActiveLink = null;
        
        document.querySelectorAll('.location-link').forEach(link => {
            // 桌面端：鼠标悬停显示 Tooltip
            link.addEventListener('mouseenter', (e) => {
                if (isTouchDevice) return;
                showTooltip(link, e);
            });
            
            link.addEventListener('mousemove', (e) => {
                if (isTouchDevice) return;
                positionTooltip(e);
            });
            
            link.addEventListener('mouseleave', () => {
                if (isTouchDevice) return;
                hideTooltip();
            });
            
            // 触摸设备：点击显示 Tooltip，点击 Tooltip 跳转
            link.addEventListener('click', (e) => {
                if (!isTouchDevice) return;
                
                // 点击链接显示 Tooltip，阻止跳转
                e.preventDefault();
                currentActiveLink = link;
                showTooltipTouch(link);
            });
        });
        
        // 点击 Tooltip 卡片跳转到地图（触摸设备）
        tooltip.addEventListener('click', (e) => {
            if (!isTouchDevice) return;
            if (currentActiveLink) {
                window.open(currentActiveLink.href, '_blank');
                hideTooltip();
                currentActiveLink = null;
            }
        });
        
        // 点击其他地方关闭 Tooltip（触摸设备）
        document.addEventListener('click', (e) => {
            if (!isTouchDevice) return;
            if (!e.target.closest('.location-link') && !e.target.closest('.custom-tooltip')) {
                hideTooltip();
                currentActiveLink = null;
            }
        });
        
        function showTooltip(link, e) {
            const title = link.textContent.replace('📍', '').trim();
            const description = link.dataset.tooltip || link.dataset.description || '';
            const image = link.dataset.image || '';
            
            tooltipTitle.textContent = title;
            tooltipDescription.textContent = description;
            
            if (image) {
                tooltipImage.src = image;
                tooltipImage.style.display = 'block';
            } else {
                tooltipImage.style.display = 'none';
            }
            
            tooltip.classList.add('show');
            positionTooltip(e);
        }
        
        function showTooltipTouch(link) {
            const title = link.textContent.replace('📍', '').trim();
            const description = link.dataset.tooltip || link.dataset.description || '';
            const image = link.dataset.image || '';
            
            tooltipTitle.textContent = title;
            tooltipDescription.textContent = description;
            
            if (image) {
                tooltipImage.src = image;
                tooltipImage.style.display = 'block';
            } else {
                tooltipImage.style.display = 'none';
            }
            
            tooltip.classList.add('show');
            tooltip.classList.add('touch-mode');
            positionTooltipTouch(link);
        }
        
        function hideTooltip() {
            tooltip.classList.remove('show');
            tooltip.classList.remove('touch-mode');
        }
        
        function positionTooltip(e) {
            const padding = 15;
            let left = e.clientX + padding;
            let top = e.clientY + padding;
            
            const tooltipRect = tooltip.getBoundingClientRect();
            
            if (left + tooltipRect.width > window.innerWidth) {
                left = e.clientX - tooltipRect.width - padding;
            }
            if (top + tooltipRect.height > window.innerHeight) {
                top = e.clientY - tooltipRect.height - padding;
            }
            
            tooltip.style.left = left + 'px';
            tooltip.style.top = top + 'px';
        }
        
        function positionTooltipTouch(link) {
            const linkRect = link.getBoundingClientRect();
            const tooltipRect = tooltip.getBoundingClientRect();
            const padding = 10;
            
            // 定位在链接下方
            let left = linkRect.left + (linkRect.width / 2) - (tooltipRect.width / 2);
            let top = linkRect.bottom + padding;
            
            // 确保不超出屏幕边界
            if (left < padding) {
                left = padding;
            }
            if (left + tooltipRect.width > window.innerWidth - padding) {
                left = window.innerWidth - tooltipRect.width - padding;
            }
            if (top + tooltipRect.height > window.innerHeight - padding) {
                // 如果下方空间不足，显示在上方
                top = linkRect.top - tooltipRect.height - padding;
            }
            
            tooltip.style.left = left + 'px';
            tooltip.style.top = top + 'px';
        }
    </script>
</body>
</html>
```

## 使用说明

### 1. 添加共享相册横幅
在页面顶部（header 之后）添加醒目的共享相册入口：

```html
<!-- 共享相册横幅 -->
<section class="photo-share-banner">
    <h2>📸 共享相册 📷</h2>
    <p>记录我们的美好时光！欢迎大家上传照片和视频到共享相册</p>
    <a href="https://photos.app.goo.gl/你的Google相册链接"
       target="_blank"
       class="photo-share-button">
        🌟 点击上传照片/视频 🌟
    </a>
</section>
```

**设置步骤：**
1. 在 Google Photos 创建共享相册
2. 获取相册分享链接
3. 替换模板中的链接地址
4. 可自定义横幅文字和按钮文本

**设计特点：**
- 红橙渐变背景，醒目吸睛
- 脉冲动画效果（阴影跳动）
- 白色大按钮，悬停有浮起效果
- 移动端和桌面端自适应

### 2. 创建地点链接
为每个地点创建可点击的链接，格式如下：
```html
<!-- 推荐格式：使用 data-tooltip 属性 -->
<a href="https://www.google.com/maps/place/Hundertwasser+Art+Centre" 
   target="_blank" 
   class="location-link"
   data-tooltip="奥地利艺术家百水设计的独特建筑，色彩斑斓，楼顶有森林花园"
   data-image="https://images.unsplash.com/photo-1499856871958-5b9627545d1a?w=800&q=80">
    Hundertwasser Art Centre <span class="icon">📍</span>
</a>

<!-- 实际项目中的完整示例（含多语言支持） -->
<li data-zh="抵达 <span class='highlight'><a href='https://www.google.com/maps/place/Whangarei,+New+Zealand' target='_blank' class='location-link' data-tooltip='北地区最大城市，人口约5.5万' data-image='https://images.unsplash.com/photo-xxx.jpg'>Whangārei<span class='icon'>📍</span></a></span>" 
    data-en="Arrive at <span class='highlight'><a href='https://www.google.com/maps/place/Whangarei,+New+Zealand' target='_blank' class='location-link' data-tooltip='Largest city in Northland with about 55,000 people'>Whangārei<span class='icon'>📍</span></a></span>">
    抵达 <span class="highlight"><a href="https://www.google.com/maps/place/Whangarei,+New+Zealand" target="_blank" class="location-link" data-tooltip="北地区最大城市，人口约5.5万">Whangārei<span class="icon">📍</span></a></span>
</li>
```

### 3. Google Maps URL 格式
**推荐使用 search API 格式**（兼容性最好）：
- 格式：`https://www.google.com/maps/search/?api=1&query=地点名称+城市+国家`
- 空格用 `+` 替代
- 示例：
  - `https://www.google.com/maps/search/?api=1&query=New+World+Supermarket+Morrinsville+New+Zealand`
  - `https://www.google.com/maps/search/?api=1&query=Hundertwasser+Art+Centre+Whangarei`
- 带坐标：`https://www.google.com/maps/search/?api=1&query=-36.8485,174.7633`

**备选 place 路径格式**（仅适用于知名地标）：
- 格式：`https://www.google.com/maps/place/地点名称`
- 示例：`https://www.google.com/maps/place/Whangarei,+New+Zealand`
- ⚠️ 注意：对于超市、商店等非知名地标可能无法正确跳转

**命名建议**：
- 包含城市/国家名以提高精准度：`Napier+New+Zealand` 而非仅 `Napier`
- **商店/超市等连锁店**：使用 search API + 完整描述
  - ❌ 错误：`place/New+World+Morrinsville`
  - ✅ 正确：`search/?api=1&query=New+World+Supermarket+Morrinsville+New+Zealand`

### 4. Tooltip 数据属性
每个地点链接需要添加以下属性：
- `data-tooltip`: 地点的简短描述（会显示在悬停提示中）
- `data-image`: 地点图片 URL（推荐使用 Unsplash 等免费图片源）

```html
data-tooltip="26米高的美丽瀑布，有短步道环绕，是旺格雷最受欢迎的景点之一"
data-image="https://images.unsplash.com/photo-1432405972618-c60b0225b8f9?w=800&q=80"
```

### 5. 更新版本信息
每次更新行程时，修改页脚的版本号：
```html
<p data-zh="版本 2.1 | 更新于 2024-12-02" data-en="Version 2.1 | Updated Dec 2, 2024">
    版本 2.1 | 更新于 2024-12-02
</p>
```

### 6. 添加新的每日卡片
复制 `.day-card` 结构，修改日期编号和内容

### 7. 自定义颜色主题
- 主色调：修改 `#667eea` 和 `#764ba2`
- 强调色：可添加第二主题色如 `#ee0979`（用于第二段行程）

## 版本历史模板

```markdown
## 更新日志

### v1.6 (2025-12-03)
- 📸 添加醒目的共享相册横幅
- 提供 Google Photos 共享相册链接
- 脉冲动画效果，吸引用户上传照片

### v1.5 (2025-12-03)
- 🗺️ 新增返程7个观光景点
- 详细的时间安排和停留建议
- 丰富旅行体验

### v1.4 (2025-12-03)
- 📅 优化海滩活动时间安排
- 添加详细时间表和分工说明

### v1.3 (2025-12-03)
- 🐛 修复手机端 Tooltip 点击无法跳转的 bug
- 添加 `pointer-events: auto` 使触摸模式下的 Tooltip 可点击
- 完善触摸设备交互体验

### v1.2 (2025-12-03)
- 添加手机端 Tooltip 触摸提示
- 优化移动端显示

### v1.1 (2025-12-02)
- 添加 Tooltip 图片预览功能
- 优化移动端显示
- 修复语言切换 bug

### v1.0 (2025-11-20)
- 初始版本发布
- 包含基础行程规划功能
```

## 最佳实践

1. **共享相册设置**：
   - 提前创建 Google Photos 共享相册
   - 设置为"任何有链接的人都可以添加照片"
   - 将相册链接放在页面顶部醒目位置
   - 提醒参与者活动期间及时上传照片
2. **地点命名**：使用完整地名，包含城市/国家以提高 Google Maps 搜索准确性
3. **图片优化**：
   - Tooltip 图片建议使用 Unsplash 等高质量免费图片源
   - URL 参数添加 `?w=800&q=80` 控制尺寸和质量
4. **响应式测试**：确保在手机和平板上正常显示
5. **定期更新**：每次修改行程后更新版本号和日期
6. **备份**：保留每个主要版本的备份
7. **多语言支持**：使用 `data-zh` 和 `data-en` 属性存储翻译文本
8. **触摸设备支持**：
   - 点击地点链接显示 Tooltip 卡片
   - 点击 Tooltip 卡片跳转到 Google Maps
   - 点击其他区域自动关闭 Tooltip
9. **Google Maps 链接验证**：
   - 发布前务必在手机和电脑上测试所有地点链接
   - 连锁店/超市等需使用完整街道地址

## 常用图片资源

```
Unsplash 图片格式：
https://images.unsplash.com/photo-{id}?w=800&q=80

示例：
- 自然风景：https://images.unsplash.com/photo-1469474968028-56623f02e42e?w=800&q=80
- 瀑布：https://images.unsplash.com/photo-1432405972618-c60b0225b8f9?w=800&q=80
- 海滨：https://images.unsplash.com/photo-1559827260-dc66d52bef19?w=800&q=80
```

## 示例项目

参考：
- `2025 Xmas Trip/index.html` - 完整旅行计划（中英文双语）
- `2025 Xmas Camping/index.html` - 露营计划（触摸设备优化）

功能特性：
- 完整的地点卡片与 Google Maps 链接
- 桌面端：鼠标悬停显示 Tooltip
- 触摸设备：第一次点击显示 Tooltip，第二次点击跳转
- 版本信息追踪
- 响应式设计

## 已知问题及解决方案

### 问题1：Google Maps 链接跳转到错误位置
**原因**：使用 `place/` 路径对于非知名地标（如超市、商店）可能无法识别
**解决**：使用 `search/?api=1&query=` 格式，并包含完整描述（地点类型+名称+城市+国家）

### 问题2：手机端点击直接跳转，没有显示 Tooltip
**原因**：未处理触摸设备的交互逻辑
**解决**：检测触摸设备，点击链接显示 Tooltip，点击 Tooltip 卡片跳转

### 问题3：手机端显示 Tooltip 后无法跳转
**原因**：CSS 设置了 `pointer-events: none`，阻止 Tooltip 接收点击事件
**解决**：在 `.custom-tooltip.touch-mode` 中添加 `pointer-events: auto;`，使触摸模式下的 Tooltip 可以接收点击事件

```css
.custom-tooltip.touch-mode {
    cursor: pointer;
    pointer-events: auto;  /* 关键：启用触摸模式下的点击事件 */
}
```

同时确保 JavaScript 中有 Tooltip 点击事件监听器：
```javascript
tooltip.addEventListener('click', (e) => {
    if (!isTouchDevice) return;
    if (currentActiveLink) {
        window.open(currentActiveLink.href, '_blank');
        hideTooltip();
        currentActiveLink = null;
    }
});
```
