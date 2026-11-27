[index.html](https://github.com/user-attachments/files/35492288/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="课程网页作业，三页面简单网站">
    <title>首页 - 我的网站</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 导航栏 -->
    <header>
        <h1>我的小网站</h1>
        <nav>
            <a href="index.html" class="active">首页</a>
            <a href="page1.html">成绩表</a>
            <a href="page2.html">关于</a>
        </nav>
    </header>

    <main>
        <section class="card">
            <img src="https://picsum.photos/800/300?random=1" alt="首页配图">
            <h2>欢迎访问</h2>
            <p>这是一个由三个页面组成的简单网站，使用 HTML 搭建结构，CSS 统一控制样式。点击上方导航可以在页面之间跳转。</p>
            <a href="page1.html" class="btn">查看成绩表</a>
        </section>
    </main>

    <footer>
        <p>© 2026 网页作业</p>
    </footer>
</body>
</html>
[page1.html](https://github.com/user-attachments/files/35492301/page1.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="课程网页作业，三页面简单网站">
    <title>首页 - 我的网站</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 导航栏 -->
    <header>
        <h1>我的小网站</h1>
        <nav>
            <a href="index.html" class="active">首页</a>
            <a href="page1.html">成绩表</a>
            <a href="page2.html">关于</a>
        </nav>
    </header>

    <main>
        <section class="card">
            <img src="https://picsum.photos/800/300?random=1" alt="首页配图">
            <h2>欢迎访问</h2>
            <p>这是一个由三个页面组成的简单网站，使用 HTML 搭建结构，CSS 统一控制样式。点击上方导航可以在页面之间跳转。</p>
            <a href="page1.html" class="btn">查看成绩表</a>
        </section>
    </main>

    <footer>
        <p>© 2026 网页作业</p>
    </footer>
</body>
</html>
[page2.html](https://github.com/user-attachments/files/35492306/page2.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="网站制作说明页面">
    <title>关于 - 我的网站</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>我的小网站</h1>
        <nav>
            <a href="index.html">首页</a>
            <a href="page1.html">成绩表</a>
            <a href="page2.html" class="active">关于</a>
        </nav>
    </header>

    <main>
        <section class="card">
            <img src="https://picsum.photos/800/300?random=3" alt="关于配图">
            <h2>关于本站</h2>
            <p>本网站共有三个页面：首页、成绩表、关于。所有页面共用同一个 style.css 样式文件，导航栏可以在各页面之间正常跳转。</p>
            <p>页面使用响应式布局，在电脑和手机上都能正常浏览。</p>
            <a href="index.html" class="btn">返回首页</a>
        </section>
    </main>

    <footer>
        <p>© 2026 网页作业</p>
    </footer>
</body>
</html>
[style.css](https://github.com/user-attachments/files/35492316/style.css)
/* 全局基础样式 */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "微软雅黑", sans-serif;
}

body {
    background-color: #f2f4f7;
    color: #333;
    line-height: 1.6;
}

/* 头部导航 */
header {
    background-color: #34495e;
    color: #fff;
    padding: 20px;
    text-align: center;
}

nav {
    margin-top: 10px;
}

nav a {
    color: #fff;
    text-decoration: none;
    margin: 0 12px;
}

nav a.active {
    color: #5dade2;
    font-weight: bold;
}

/* 内容区域 */
main {
    width: 90%;
    max-width: 900px;
    margin: 20px auto;
}

.card {
    background-color: #fff;
    padding: 20px;
    border-radius: 8px;
}

.card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 12px;
}

h2 {
    margin-bottom: 10px;
    color: #34495e;
}

p {
    margin-bottom: 12px;
}

/* 按钮 */
.btn {
    display: inline-block;
    background-color: #5dade2;
    color: #fff;
    border: none;
    padding: 10px 20px;
    border-radius: 6px;
    text-decoration: none;
    cursor: pointer;
    font-size: 15px;
}

.btn:hover {
    background-color: #2e86c1;
}

/* 表格 */
table {
    width: 100%;
    border-collapse: collapse;
    margin: 10px 0 16px;
}

th, td {
    border: 1px solid #ccc;
    padding: 10px;
    text-align: center;
}

th {
    background-color: #5dade2;
    color: #fff;
}

/* 页脚 */
footer {
    text-align: center;
    padding: 18px;
    background-color: #34495e;
    color: #fff;
    margin-top: 30px;
}

/* 手机适配 */
@media (max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 6px 10px;
    }
}
