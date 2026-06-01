<!DOCTYPE html>  
<html lang="vi">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Menu & Discord</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
        }  
        body {  
            background-color: #1e1f22;   
            color: #fff;  
            display: flex;  
            height: 100vh;  
            overflow: hidden;  
        }  
        .container {  
            display: flex;  
            width: 100%;  
            height: 100%;  
        }  
        /* MỤC 1: MENU (Bên trái) */  
        .menu-section {  
            width: 280px;   
            background-color: #2b2d31;  
            padding: 30px 20px;  
            display: flex;  
            flex-direction: column;  
            border-right: 2px solid #1e1f22;  
            flex-shrink: 0;   
        }  
        .menu-section h2 {  
            margin-bottom: 20px;  
            color: #5865F2;   
            font-size: 22px;  
            text-transform: uppercase;  
        }  
        .menu-list {  
            list-style: none;  
        }  
        .menu-list li {  
            margin-bottom: 12px;  
        }  
        .menu-list a {  
            color: #dbdee1;  
            text-decoration: none;  
            font-size: 17px;  
            display: block;  
            padding: 12px 15px;  
            border-radius: 6px;  
            background-color: #35373c;  
            font-weight: 500;  
        }  
        /* MỤC 2: DISCORD (Bên phải) */  
        .discord-section {  
            flex: 1;   
            background-color: #313338;  
            display: flex;  
            flex-direction: column;  
            padding: 25px;  
        }  
        .discord-section h2 {  
            margin-bottom: 15px;  
            font-size: 22px;  
        }  
        .discord-widget {  
            width: 100%;  
            height: 100%;  
            border: none;  
            border-radius: 8px;  
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);  
        }  
        /* Tự động tối ưu khi xoay dọc iPad hoặc dùng điện thoại */  
        @media (max-width: 768px) {  
            .container { flex-direction: column; }  
            body { overflow: auto; }  
            .menu-section { width: 100%; border-right: none; border-bottom: 2px solid #1e1f22; }  
            .discord-section { height: 600px; padding: 15px; }  
        }  
    </style>  
</head>  
<body>  
    <div class="container">  
        <!-- MỤC 1: MENU -->  
        <section class="menu-section">  
            <h2>DANH MỤC</h2>  
            <ul class="menu-list">  
                <li><a href="#trang-chu">🏠 Trang Chủ</a></li>  
                <li><a href="#tin-tuc">📰 Tin Tức</a></li>  
                <li><a href="#nap-the">💳 Nạp Thẻ</a></li>  
                <li><a href="#ho-tro">🛠️ Hỗ Trợ</a></li>  
            </ul>  
        </section>  
        <!-- MỤC 2: DISCORD -->  
        <section class="discord-section">  
            <h2>CỘNG ĐỒNG DISCORD</h2>  
            <!-- Thay link Discord của bạn vào đoạn src bên dưới -->  
            <iframe class="discord-widget"   
                    src=[ https://discord.gg/NVANujBGn ](https://discord.gg/NVANujBGn)id=123456789012345678&theme=dark"   
                    allowtransparency="true"   
                    frameborder="0"   
                    sandbox="allow-popups allow-popups-to-escape-sandbox allow-same-origin allow-scripts">  
            </iframe>  
        </section>  
    </div>  
</body>  
</html>  
