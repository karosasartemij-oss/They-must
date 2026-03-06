<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Munis - социальная сеть</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #0b0b0b;
            color: white;
            height: 100vh;
            display: flex;
            flex-direction: column;
        }
        /* Шапка */
        .header {
            background: #1f2c33;
            padding: 12px 15px;
            display: flex;
            align-items: center;
            border-bottom: 1px solid #2b3b44;
        }
        .header-avatar {
            width: 40px;
            height: 40px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-right: 10px;
            overflow: hidden;
            cursor: pointer;
            position: relative;
        }
        .header-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .online-indicator {
            position: absolute;
            bottom: 2px;
            right: 2px;
            width: 12px;
            height: 12px;
            background: #31b131;
            border-radius: 50%;
            border: 2px solid #1f2c33;
        }
        .header h1 {
            flex: 1;
            font-size: 24px;
            color: white;
            font-weight: 600;
        }
        .share-link {
            background: #2b5278;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 14px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .share-link:hover {
            background: #1e3d5a;
        }
        /* Главный контейнер */
        .main-container {
            flex: 1;
            overflow-y: auto;
            background: #0b141a;
            display: flex;
            flex-direction: column;
        }
        /* Поиск */
        .search-section {
            padding: 10px 15px;
            background: #1f2c33;
            margin: 10px 15px;
            border-radius: 25px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .search-icon {
            color: #8b9aa8;
            font-size: 18px;
        }
        .search-input {
            flex: 1;
            background: transparent;
            border: none;
            color: white;
            font-size: 16px;
            outline: none;
        }
        .search-input::placeholder {
            color: #8b9aa8;
        }
        /* Категории */
        .categories {
            display: flex;
            gap: 10px;
            padding: 0 15px;
            margin-bottom: 15px;
            overflow-x: auto;
        }
        .category {
            background: #1f2c33;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 14px;
            color: #8b9aa8;
            display: flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            cursor: pointer;
        }
        .category.active {
            background: #2b5278;
            color: white;
        }
        /* Список чатов/контактов */
        .items-list {
            flex: 1;
            padding: 0 15px;
        }
        .list-item {
            display: flex;
            align-items: center;
            padding: 12px 0;
            border-bottom: 1px solid #1f2c33;
            cursor: pointer;
            position: relative;
        }
        .item-avatar {
            width: 50px;
            height: 50px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            margin-right: 15px;
            overflow: hidden;
            position: relative;
        }
        .item-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .item-online {
            position: absolute;
            bottom: 2px;
            right: 2px;
            width: 12px;
            height: 12px;
            background: #31b131;
            border-radius: 50%;
            border: 2px solid #0b141a;
        }
        .item-info {
            flex: 1;
        }
        .item-name-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
        }
        .item-name {
            font-weight: 500;
            font-size: 16px;
            display: flex;
            align-items: center;
            gap: 5px;
            color: white;
        }
        .item-time {
            color: #8b9aa8;
            font-size: 12px;
        }
        .item-last-message {
            color: #8b9aa8;
            font-size: 14px;
            display: flex;
            justify-content: space-between;
        }
        .item-badge {
            background: #2b5278;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
        }
        .bot-badge, .channel-badge, .group-badge {
            background: #8b9aa8;
            color: white;
            padding: 2px 6px;
            border-radius: 10px;
            font-size: 10px;
        }
        .channel-badge {
            background: #c45b5b;
        }
        .group-badge {
            background: #2b5278;
        }
        .member-count {
            color: #8b9aa8;
            font-size: 12px;
            margin-left: 5px;
        }
        /* Нижняя навигация */
        .bottom-nav {
            background: #1f2c33;
            display: flex;
            justify-content: space-around;
            padding: 8px 0;
            border-top: 1px solid #2b3b44;
            position: relative;
        }
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #8b9aa8;
            font-size: 11px;
            cursor: pointer;
            flex: 1;
        }
        .nav-item.active {
            color: #2b5278;
        }
        .nav-icon {
            font-size: 22px;
            margin-bottom: 2px;
        }
        .create-btn {
            background: #2b5278;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            position: absolute;
            bottom: 25px;
            left: 50%;
            transform: translateX(-50%);
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
            cursor: pointer;
            border: 3px solid #0b141a;
        }
        /* Окно чата */
        .chat-window {
            display: none;
            flex-direction: column;
            height: 100%;
            background: #0b141a;
        }
        .chat-header {
            background: #1f2c33;
            padding: 12px 15px;
            display: flex;
            align-items: center;
            border-bottom: 1px solid #2b3b44;
        }
        .back-btn {
            font-size: 24px;
            margin-right: 15px;
            cursor: pointer;
            color: #2b5278;
        }
        .chat-header-avatar {
            width: 40px;
            height: 40px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-right: 10px;
            overflow: hidden;
            cursor: pointer;
            position: relative;
        }
        .chat-header-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .chat-header-info {
            flex: 1;
        }
        .chat-header-name {
            font-weight: 500;
            font-size: 18px;
            display: flex;
            align-items: center;
            gap: 5px;
            color: white;
        }
        .chat-header-status {
            color: #8b9aa8;
            font-size: 13px;
        }
        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        .message {
            max-width: 80%;
            padding: 8px 12px;
            border-radius: 18px;
            word-wrap: break-word;
        }
        .my-message {
            background: #2b5278;
            align-self: flex-end;
            border-bottom-right-radius: 4px;
        }
        .other-message {
            background: #1f2c33;
            align-self: flex-start;
            border-bottom-left-radius: 4px;
        }
        .message-header {
            font-size: 12px;
            margin-bottom: 3px;
            color: #8b9aa8;
        }
        .message-time {
            font-size: 10px;
            color: #8b9aa8;
            text-align: right;
            margin-top: 3px;
        }
        .sticker {
            font-size: 48px;
        }
        .message-image {
            max-width: 200px;
            border-radius: 10px;
            cursor: pointer;
        }
        .poll-message {
            background: #1f2c33;
            padding: 12px;
            border-radius: 15px;
        }
        .poll-question {
            font-weight: 500;
            margin-bottom: 10px;
            color: white;
        }
        .poll-option {
            background: #2b3b44;
            padding: 8px 12px;
            margin: 5px 0;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            cursor: pointer;
            color: white;
        }
        .poll-option:hover {
            background: #2b5278;
        }
        .poll-votes {
            color: #8b9aa8;
        }
        /* Панель ввода сообщения */
        .chat-input-area {
            background: #1f2c33;
            padding: 10px;
            border-top: 1px solid #2b3b44;
        }
        .attach-buttons {
            display: flex;
            gap: 15px;
            padding: 5px 10px;
            margin-bottom: 5px;
        }
        .attach-btn {
            color: #8b9aa8;
            font-size: 24px;
            cursor: pointer;
        }
        .input-row {
            display: flex;
            gap: 10px;
            align-items: center;
        }
        .chat-input {
            flex: 1;
            background: #2b3b44;
            border: none;
            border-radius: 20px;
            padding: 12px 15px;
            color: white;
            font-size: 16px;
        }
        .chat-send-btn {
            background: #2b5278;
            color: white;
            border: none;
            border-radius: 50%;
            width: 45px;
            height: 45px;
            font-size: 20px;
            cursor: pointer;
        }
        /* Посты */
        .posts-screen {
            display: none;
            flex: 1;
            overflow-y: auto;
            background: #0b141a;
            padding: 15px;
        }
        .create-post {
            background: #1f2c33;
            border-radius: 15px;
            padding: 15px;
            margin-bottom: 20px;
        }
        .create-post textarea {
            width: 100%;
            background: #2b3b44;
            border: none;
            border-radius: 10px;
            padding: 12px;
            color: white;
            font-size: 16px;
            margin-bottom: 10px;
            resize: vertical;
        }
        .create-post-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }
        .create-post-btn {
            background: #2b5278;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
        }
        .post-item {
            background: #1f2c33;
            border-radius: 15px;
            margin-bottom: 15px;
            overflow: hidden;
        }
        .post-header {
            padding: 12px;
            display: flex;
            align-items: center;
            border-bottom: 1px solid #2b3b44;
        }
        .post-avatar {
            width: 40px;
            height: 40px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-right: 10px;
            overflow: hidden;
            position: relative;
        }
        .post-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .post-user-info {
            flex: 1;
        }
        .post-username {
            font-weight: 500;
            font-size: 15px;
            color: white;
        }
        .post-nickname {
            color: #8b9aa8;
            font-size: 13px;
        }
        .post-content {
            padding: 15px;
        }
        .post-text {
            margin-bottom: 10px;
            color: white;
        }
        .post-image {
            width: 100%;
            border-radius: 10px;
            margin-bottom: 10px;
            cursor: pointer;
        }
        .post-actions {
            padding: 10px 12px;
            border-top: 1px solid #2b3b44;
            display: flex;
            gap: 20px;
        }
        .post-action {
            display: flex;
            align-items: center;
            gap: 5px;
            color: #8b9aa8;
            cursor: pointer;
        }
        .post-action.active {
            color: #2b5278;
        }
        .post-comments {
            padding: 10px 12px;
            background: #0b141a;
            border-top: 1px solid #2b3b44;
        }
        .comment-item {
            display: flex;
            gap: 10px;
            margin-bottom: 10px;
            font-size: 14px;
        }
        .comment-author {
            color: #2b5278;
            font-weight: 500;
        }
        .comment-text {
            color: white;
        }
        .comment-input {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }
        .comment-input input {
            flex: 1;
            background: #2b3b44;
            border: none;
            border-radius: 15px;
            padding: 8px 12px;
            color: white;
        }
        .comment-save {
            color: #2b5278;
            cursor: pointer;
        }
        /* Экран профиля */
        .profile-screen {
            display: none;
            flex: 1;
            overflow-y: auto;
            background: #0b141a;
            padding: 15px;
        }
        .profile-header {
            display: flex;
            align-items: center;
            padding: 20px;
            background: #1f2c33;
            border-radius: 15px;
            margin-bottom: 20px;
            cursor: pointer;
        }
        .profile-avatar {
            width: 70px;
            height: 70px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 35px;
            margin-right: 15px;
            overflow: hidden;
            cursor: pointer;
            position: relative;
        }
        .profile-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .profile-online {
            position: absolute;
            bottom: 5px;
            right: 5px;
            width: 15px;
            height: 15px;
            background: #31b131;
            border-radius: 50%;
            border: 2px solid #1f2c33;
        }
        .profile-info {
            flex: 1;
        }
        .profile-name {
            font-size: 20px;
            font-weight: 500;
            margin-bottom: 5px;
            color: white;
        }
        .profile-phone {
            color: #8b9aa8;
            font-size: 14px;
        }
        .settings-section {
            background: #1f2c33;
            border-radius: 15px;
            margin-bottom: 20px;
            overflow: hidden;
        }
        .settings-header {
            padding: 15px;
            background: #2b3b44;
            color: #8b9aa8;
            font-size: 14px;
            font-weight: 500;
        }
        .settings-item {
            padding: 15px;
            border-bottom: 1px solid #2b3b44;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            color: white;
        }
        .settings-item:last-child {
            border-bottom: none;
        }
        .settings-item-left {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .settings-icon {
            width: 30px;
            height: 30px;
            background: #2b5278;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 16px;
        }
        /* Экран входа */
        .auth-screen {
            display: none;
            flex: 1;
            background: #0b141a;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .auth-container {
            background: #1f2c33;
            border-radius: 20px;
            padding: 30px;
            width: 100%;
            max-width: 350px;
            text-align: center;
        }
        .auth-logo {
            font-size: 60px;
            margin-bottom: 20px;
        }
        .auth-title {
            font-size: 28px;
            font-weight: 600;
            margin-bottom: 30px;
            color: #2b5278;
        }
        .auth-input {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            background: #2b3b44;
            border: none;
            border-radius: 10px;
            color: white;
            font-size: 16px;
        }
        .auth-btn {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            background: #2b5278;
            border: none;
            border-radius: 10px;
            color: white;
            font-size: 16px;
            font-weight: 500;
            cursor: pointer;
        }
        .auth-switch-btn {
            background: transparent;
            color: #8b9aa8;
            border: 1px solid #2b3b44;
        }
        /* Модальные окна */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.8);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        .modal-content {
            background: #1f2c33;
            padding: 20px;
            border-radius: 20px;
            width: 90%;
            max-width: 350px;
            max-height: 80vh;
            overflow-y: auto;
        }
        .modal-content h3 {
            margin-bottom: 15px;
            color: white;
        }
        .modal-content input, .modal-content select, .modal-content textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            background: #2b3b44;
            border: none;
            border-radius: 10px;
            color: white;
            font-size: 16px;
        }
        .modal-buttons {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }
        .modal-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            background: #2b5278;
            color: white;
            cursor: pointer;
        }
        .cancel-btn {
            background: #2b3b44;
        }
        .avatar-large {
            width: 200px;
            height: 200px;
            margin: 20px auto;
            border-radius: 50%;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            background: #2b5278;
            font-size: 80px;
        }
        .avatar-large img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .share-modal {
            text-align: center;
        }
        .share-link-input {
            background: #2b3b44;
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            word-break: break-all;
            font-size: 14px;
        }
        .qr-code {
            width: 200px;
            height: 200px;
            margin: 20px auto;
            background: white;
            padding: 10px;
            border-radius: 10px;
        }
        .qr-code img {
            width: 100%;
            height: 100%;
        }
        .copy-btn {
            background: #2b5278;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 10px;
            width: 100%;
            font-size: 16px;
            cursor: pointer;
            margin: 10px 0;
        }
    </style>
</head>
<body>
    <!-- Шапка -->
    <div class="header">
        <div class="header-avatar" id="headerAvatar" onclick="showAvatarPreview()">
            👤
            <span class="online-indicator" id="headerOnline"></span>
        </div>
        <h1>Munis</h1>
        <div class="share-link" onclick="showShareModal()">
            <span>🔗</span> Поделиться
        </div>
    </div>

    <!-- Основной контент -->
    <div id="mainContainer" class="main-container"></div>

    <!-- Нижняя навигация -->
    <div class="bottom-nav" id="bottomNav" style="display: none;">
        <div class="nav-item active" onclick="switchMainScreen('chats')">
            <span class="nav-icon">💬</span>
            <span>Чаты</span>
        </div>
        <div class="nav-item" onclick="switchMainScreen('posts')">
            <span class="nav-icon">📱</span>
            <span>Посты</span>
        </div>
        <div class="nav-item" onclick="switchMainScreen('contacts')">
            <span class="nav-icon">👥</span>
            <span>Контакты</span>
        </div>
        <div class="nav-item" onclick="switchMainScreen('profile')">
            <span class="nav-icon">⚙️</span>
            <span>Настройки</span>
        </div>
        <div class="create-btn" onclick="showCreateChatModal()">➕</div>
    </div>

    <!-- Окно чата -->
    <div id="chatWindow" class="chat-window">
        <div class="chat-header">
            <span class="back-btn" onclick="closeChat()">←</span>
            <div class="chat-header-avatar" id="chatHeaderAvatar" onclick="showChatAvatarPreview()">
                👤
                <span class="online-indicator" id="chatHeaderOnline"></span>
            </div>
            <div class="chat-header-info">
                <div class="chat-header-name" id="chatHeaderName"></div>
                <div class="chat-header-status" id="chatHeaderStatus"></div>
            </div>
            <span class="header-icon" onclick="showChatSettings()" style="font-size: 20px; cursor: pointer;">⚙️</span>
        </div>
        <div class="chat-messages" id="chatMessages"></div>
        <div class="chat-input-area" id="chatInputArea">
            <div class="attach-buttons" id="attachButtons">
                <span class="attach-btn" onclick="showStickers()">😊</span>
                <span class="attach-btn" onclick="showEmoji()">😀</span>
                <span class="attach-btn" onclick="showImageUpload()">📷</span>
                <span class="attach-btn" onclick="showPollModal()">📊</span>
            </div>
            <div class="input-row">
                <input type="text" class="chat-input" id="chatMessageInput" placeholder="Сообщение">
                <button class="chat-send-btn" id="chatSendBtn" onclick="sendChatMessage()">→</button>
            </div>
        </div>
    </div>

    <!-- Модальное окно с ссылкой -->
    <div class="modal" id="shareModal">
        <div class="modal-content share-modal">
            <h3>Поделиться Munis</h3>
            <p style="color: #8b9aa8; margin-bottom: 15px;">Отправь эту ссылку друзьям:</p>
            <div class="share-link-input" id="shareLink">https://munis.app</div>
            <div class="qr-code" id="qrCode">
                <!-- Здесь будет QR код -->
                <div style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; font-size: 14px; color: black;">
                    QR код
                </div>
            </div>
            <button class="copy-btn" onclick="copyShareLink()">📋 Копировать ссылку</button>
            <button class="modal-btn cancel-btn" onclick="closeModal('shareModal')">Закрыть</button>
        </div>
    </div>

    <!-- Другие модальные окна -->
    <div class="modal" id="createChatModal">
        <div class="modal-content">
            <h3 id="createModalTitle">Создать чат/канал</h3>
            <input type="text" id="chatNameInput" placeholder="Название">
            <input type="text" id="chatUsernameInput" placeholder="Юзернейм (например @channel)">
            <select id="chatTypeSelect">
                <option value="chat">Чат</option>
                <option value="group">Группа</option>
                <option value="channel">Канал</option>
            </select>
            <textarea id="chatDescriptionInput" placeholder="Описание" rows="3"></textarea>
            <div style="margin: 15px 0;">
                <h4>Добавить участников:</h4>
                <div id="contactsList"></div>
            </div>
            <div class="modal-buttons">
                <button class="modal-btn" onclick="createChat()">Создать</button>
                <button class="modal-btn cancel-btn" onclick="closeModal('createChatModal')">Отмена</button>
            </div>
        </div>
    </div>

    <div class="modal" id="stickersModal">
        <div class="modal-content">
            <h3>Выбери стикер</h3>
            <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin: 15px 0;">
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('😊')">😊</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('😂')">😂</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('🥰')">🥰</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('😎')">😎</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('🤔')">🤔</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('😴')">😴</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('🎉')">🎉</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendSticker('❤️')">❤️</div>
            </div>
            <button class="modal-btn cancel-btn" onclick="closeModal('stickersModal')">Отмена</button>
        </div>
    </div>

    <div class="modal" id="emojiModal">
        <div class="modal-content">
            <h3>Выбери эмодзи</h3>
            <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin: 15px 0;">
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😀')">😀</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😅')">😅</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('🥲')">🥲</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😘')">😘</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😍')">😍</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('🤩')">🤩</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😭')">😭</div>
                <div style="font-size: 40px; text-align: center; padding: 10px; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="sendEmoji('😤')">😤</div>
            </div>
            <button class="modal-btn cancel-btn" onclick="closeModal('emojiModal')">Отмена</button>
        </div>
    </div>

    <div class="modal" id="pollModal">
        <div class="modal-content">
            <h3>Создать голосование</h3>
            <input type="text" id="pollQuestion" placeholder="Вопрос">
            <input type="text" id="pollOption1" placeholder="Вариант 1">
            <input type="text" id="pollOption2" placeholder="Вариант 2">
            <input type="text" id="pollOption3" placeholder="Вариант 3 (необязательно)">
            <div class="modal-buttons">
                <button class="modal-btn" onclick="sendPoll()">Отправить</button>
                <button class="modal-btn cancel-btn" onclick="closeModal('pollModal')">Отмена</button>
            </div>
        </div>
    </div>

    <div class="modal" id="avatarPreviewModal">
        <div class="modal-content">
            <h3>Аватарка</h3>
            <div class="avatar-large" id="previewAvatar">👤</div>
            <button class="modal-btn" onclick="closeModal('avatarPreviewModal')">Закрыть</button>
        </div>
    </div>

    <div class="modal" id="editChatModal">
        <div class="modal-content">
            <h3>Настройки чата</h3>
            <div style="text-align: center; margin: 10px 0;">
                <div class="profile-avatar" style="margin: 0 auto; cursor: pointer;" onclick="changeChatAvatar()">
                    <span id="chatAvatarPreview">🖼️</span>
                </div>
            </div>
            <input type="text" id="editChatName" placeholder="Название">
            <input type="text" id="editChatUsername" placeholder="Юзернейм">
            <textarea id="editChatDescription" placeholder="Описание" rows="3"></textarea>
            <h4>Участники:</h4>
            <div id="chatMembersList"></div>
            <button class="modal-btn" onclick="addMemberToChat()" style="margin: 10px 0;">➕ Добавить участника</button>
            <div class="modal-buttons">
                <button class="modal-btn" onclick="saveChatSettings()">Сохранить</button>
                <button class="modal-btn cancel-btn" onclick="closeModal('editChatModal')">Отмена</button>
            </div>
        </div>
    </div>

    <div class="modal" id="addUserModal">
        <div class="modal-content">
            <h3>Добавить пользователя</h3>
            <input type="text" id="newUserName" placeholder="Имя пользователя">
            <input type="password" id="newUserPassword" placeholder="Пароль">
            <input type="text" id="newUserNickname" placeholder="Отображаемое имя">
            <div class="modal-buttons">
                <button class="modal-btn" onclick="addNewUser()">Добавить</button>
                <button class="modal-btn cancel-btn" onclick="closeModal('addUserModal')">Отмена</button>
            </div>
        </div>
    </div>

    <input type="file" id="imageUpload" accept="image/*" style="display: none;" onchange="sendImage(this)">
    <input type="file" id="chatAvatarUpload" accept="image/*" style="display: none;" onchange="changeChatAvatarFile(this)">
    <input type="file" id="postImageUpload" accept="image/*" style="display: none;" onchange="addPostImage(this)">

    <script>
        // ============ ДАННЫЕ ============
        let users = {
            'user1': { 
                password: 'pass1', 
                username: 'user1', 
                nickname: 'Анна Смирнова',
                phone: '+7 (999) 123-45-67', 
                avatar: '👩',
                avatarImg: null,
                contacts: ['user2', 'admin', 'maria', 'alex'],
                online: true,
                lastSeen: 'online'
            },
            'user2': { 
                password: 'pass2', 
                username: 'user2', 
                nickname: 'Иван Петров',
                phone: '+7 (999) 765-43-21', 
                avatar: '👨',
                avatarImg: null,
                contacts: ['user1', 'admin', 'maria'],
                online: false,
                lastSeen: '2 часа назад'
            },
            'admin': { 
                password: 'admin123', 
                username: 'admin', 
                nickname: 'Администратор',
                phone: '+7 (999) 000-00-00', 
                avatar: '👤',
                avatarImg: null,
                contacts: ['user1', 'user2', 'maria', 'alex'],
                online: true,
                lastSeen: 'online'
            },
            'maria': {
                password: 'maria123',
                username: 'maria',
                nickname: 'Мария Иванова',
                phone: '+7 (999) 111-22-33',
                avatar: '👩‍🦰',
                avatarImg: null,
                contacts: ['user1', 'admin'],
                online: false,
                lastSeen: '5 минут назад'
            },
            'alex': {
                password: 'alex123',
                username: 'alex',
                nickname: 'Алексей Козлов',
                phone: '+7 (999) 444-55-66',
                avatar: '👨‍🦱',
                avatarImg: null,
                contacts: ['user1', 'admin'],
                online: true,
                lastSeen: 'online'
            }
        };
        
        // Чаты и каналы
        let chats = [
            { 
                id: 1, 
                name: 'Анна', 
                nickname: 'Анна Смирнова',
                username: '@anna',
                type: 'private', 
                avatar: '👩', 
                avatarImg: null,
                members: ['user1', 'Анна'], 
                createdBy: 'system',
                description: 'Личный чат'
            },
            { 
                id: 2, 
                name: 'Иван Петров', 
                nickname: 'Иван',
                username: '@ivan',
                type: 'private', 
                avatar: '👨', 
                avatarImg: null,
                members: ['user1', 'Иван'], 
                createdBy: 'system',
                description: 'Личный чат'
            },
            { 
                id: 3, 
                name: 'Друзья', 
                nickname: 'Чат друзей',
                username: '@friends',
                type: 'group', 
                avatar: '👥', 
                avatarImg: null,
                members: ['user1', 'user2', 'admin', 'maria'], 
                createdBy: 'admin',
                description: 'Общаемся о разном',
                memberCount: 4
            },
            { 
                id: 4, 
                name: 'Новости технологий', 
                nickname: 'Tech News',
                username: '@technews',
                type: 'channel', 
                avatar: '📢', 
                avatarImg: null,
                members: ['admin'], 
                subscribers: ['user1', 'user2', 'maria', 'alex'],
                createdBy: 'admin',
                description: 'Свежие новости из мира IT',
                subscriberCount: 4
            },
            { 
                id: 5, 
                name: 'Музыкальный чат', 
                nickname: 'Music Lovers',
                username: '@music',
                type: 'group', 
                avatar: '🎵', 
                avatarImg: null,
                members: ['user1', 'admin', 'alex', 'maria'], 
                createdBy: 'alex',
                description: 'Обсуждаем музыку',
                memberCount: 4
            },
            { 
                id: 6, 
                name: 'Спорт', 
                nickname: 'Sport Channel',
                username: '@sport',
                type: 'channel', 
                avatar: '⚽', 
                avatarImg: null,
                members: ['admin'], 
                subscribers: ['user1', 'user2', 'alex'],
                createdBy: 'admin',
                description: 'Спортивные новости',
                subscriberCount: 3
            }
        ];
        
        // Сообщения
        let messages = {};
        
        // Посты
        let posts = [
            {
                id: 1,
                author: 'user1',
                nickname: 'Анна Смирнова',
                username: '@user1',
                avatar: '👩',
                text: 'Привет всем! Как у вас дела?',
                image: null,
                time: '10:30',
                likes: 5,
                liked: false,
                comments: [
                    { author: 'user2', text: 'Отлично! А у тебя?', time: '10:32' },
                    { author: 'admin', text: 'Привет!', time: '10:35' }
                ]
            },
            {
                id: 2,
                author: 'user2',
                nickname: 'Иван Петров',
                username: '@user2',
                avatar: '👨',
                text: 'Посмотрите какое фото!',
                image: 'https://via.placeholder.com/300x200/2b5278/ffffff?text=Фото',
                time: '11:15',
                likes: 12,
                liked: true,
                comments: [
                    { author: 'user1', text: 'Класс!', time: '11:20' }
                ]
            },
            {
                id: 3,
                author: 'maria',
                nickname: 'Мария Иванова',
                username: '@maria',
                avatar: '👩‍🦰',
                text: 'Сегодня отличная погода!',
                image: null,
                time: '12:45',
                likes: 3,
                liked: false,
                comments: []
            },
            {
                id: 4,
                author: 'technews',
                nickname: 'Tech News',
                username: '@technews',
                avatar: '📢',
                text: 'Вышел новый iPhone!',
                image: 'https://via.placeholder.com/300x200/c45b5b/ffffff?text=iPhone',
                time: '14:20',
                likes: 25,
                liked: false,
                comments: [
                    { author: 'alex', text: 'Круто!', time: '14:25' },
                    { author: 'user1', text: 'Хочу!', time: '14:30' }
                ]
            }
        ];
        
        // Текущие данные
        let currentUser = null;
        let currentChat = null;
        let currentScreen = 'chats';
        let currentFilter = 'all';
        let selectedContacts = [];
        let tempPostImage = null;
        
        // Загружаем сохраненные данные
        loadData();
        
        // Инициализация
        initApp();
        
        // ============ ИНИЦИАЛИЗАЦИЯ ============
        function initApp() {
            // Инициализация сообщений для чатов
            chats.forEach(chat => {
                if (!messages[chat.id]) {
                    messages[chat.id] = [
                        { username: 'Система', text: 'Чат создан', time: '00:00', isSystem: true }
                    ];
                }
            });
            updateAuthScreen();
            
            // Автоматическое сохранение каждые 30 секунд
            setInterval(saveData, 30000);
        }
        
        function loadData() {
            if (localStorage.getItem('munis_users')) {
                users = JSON.parse(localStorage.getItem('munis_users'));
            }
            if (localStorage.getItem('munis_chats')) {
                chats = JSON.parse(localStorage.getItem('munis_chats'));
            }
            if (localStorage.getItem('munis_messages')) {
                messages = JSON.parse(localStorage.getItem('munis_messages'));
            }
            if (localStorage.getItem('munis_posts')) {
                posts = JSON.parse(localStorage.getItem('munis_posts'));
            }
        }
        
        function saveData() {
            localStorage.setItem('munis_users', JSON.stringify(users));
            localStorage.setItem('munis_chats', JSON.stringify(chats));
            localStorage.setItem('munis_messages', JSON.stringify(messages));
            localStorage.setItem('munis_posts', JSON.stringify(posts));
            console.log('Данные сохранены');
        }
        
        // ============ ССЫЛКА ДЛЯ ВСЕХ ============
        function getAppUrl() {
            // Пытаемся получить реальный URL
            const url = window.location.href;
            return url;
        }
        
        window.showShareModal = function() {
            const shareLink = document.getElementById('shareLink');
            const url = getAppUrl();
            shareLink.textContent = url;
            
            // Показываем QR код (упрощенно)
            const qrDiv = document.getElementById('qrCode');
            qrDiv.innerHTML = `<div style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; font-size: 12px; color: black;">
                Отсканируй QR код
            </div>`;
            
            document.getElementById('shareModal').style.display = 'flex';
        };
        
        window.copyShareLink = function() {
            const url = getAppUrl();
            navigator.clipboard.writeText(url).then(() => {
                alert('Ссылка скопирована! Теперь отправь её друзьям 📱');
            }).catch(() => {
                alert('Ссылка: ' + url);
            });
        };
        
        // ============ УПРАВЛЕНИЕ ЭКРАНАМИ ============
        function updateAuthScreen() {
            const mainContainer = document.getElementById('mainContainer');
            const bottomNav = document.getElementById('bottomNav');
            const headerAvatar = document.getElementById('headerAvatar');
            const headerOnline = document.getElementById('headerOnline');
            
            if (!currentUser) {
                mainContainer.innerHTML = `
                    <div class="auth-screen" style="display: flex;">
                        <div class="auth-container">
                            <div class="auth-logo">💬</div>
                            <div class="auth-title">Munis</div>
                            <input type="text" class="auth-input" id="authUsername" placeholder="Имя пользователя">
                            <input type="password" class="auth-input" id="authPassword" placeholder="Пароль">
                            <button class="auth-btn" onclick="handleLogin()">Войти</button>
                            <button class="auth-btn auth-switch-btn" onclick="showRegister()">Регистрация</button>
                        </div>
                    </div>
                `;
                bottomNav.style.display = 'none';
                headerAvatar.innerHTML = '👤<span class="online-indicator" style="display: none;"></span>';
                headerOnline.style.display = 'none';
            } else {
                const user = users[currentUser];
                headerAvatar.innerHTML = (user.avatarImg ? `<img src="${user.avatarImg}">` : user.avatar) + 
                    '<span class="online-indicator" id="headerOnline"></span>';
                headerOnline.style.display = user.online ? 'block' : 'none';
                bottomNav.style.display = 'flex';
                switchMainScreen(currentScreen);
            }
        }
        
        window.switchMainScreen = function(screen) {
            currentScreen = screen;
            
            document.querySelectorAll('.nav-item').forEach(item => item.classList.remove('active'));
            const navItems = document.querySelectorAll('.nav-item');
            if (screen === 'chats') navItems[0].classList.add('active');
            else if (screen === 'posts') navItems[1].classList.add('active');
            else if (screen === 'contacts') navItems[2].classList.add('active');
            else if (screen === 'profile') navItems[3].classList.add('active');
            
            const mainContainer = document.getElementById('mainContainer');
            
            if (screen === 'chats') {
                showChatsScreen(mainContainer);
            } else if (screen === 'posts') {
                showPostsScreen(mainContainer);
            } else if (screen === 'contacts') {
                showContactsScreen(mainContainer);
            } else if (screen === 'profile') {
                showProfileScreen(mainContainer);
            }
        };
        
        // ============ ЭКРАН ЧАТОВ ============
        function showChatsScreen(container) {
            let html = `
                <div class="search-section">
                    <span class="search-icon">🔍</span>
                    <input type="text" class="search-input" id="searchInput" placeholder="Поиск людей, чатов, каналов..." oninput="searchAll(this.value)">
                </div>
                <div class="categories">
                    <div class="category ${currentFilter === 'all' ? 'active' : ''}" onclick="filterChats('all')">Все</div>
                    <div class="category ${currentFilter === 'private' ? 'active' : ''}" onclick="filterChats('private')">👤 Личные</div>
                    <div class="category ${currentFilter === 'group' ? 'active' : ''}" onclick="filterChats('group')">👥 Группы</div>
                    <div class="category ${currentFilter === 'channel' ? 'active' : ''}" onclick="filterChats('channel')">📢 Каналы</div>
                </div>
                <div class="items-list" id="chatsList">
            `;
            
            let filteredChats = chats.filter(chat => 
                (chat.members?.includes(currentUser) || chat.subscribers?.includes(currentUser))
            );
            
            if (currentFilter !== 'all') {
                filteredChats = filteredChats.filter(chat => chat.type === currentFilter);
            }
            
            filteredChats.forEach(chat => {
                const lastMsg = messages[chat.id]?.slice(-1)[0] || { text: 'Нет сообщений', time: '' };
                const unread = 0;
                
                let status = '';
                let statusText = '';
                if (chat.type === 'group') {
                    statusText = `${chat.memberCount || chat.members.length} участников`;
                } else if (chat.type === 'channel') {
                    statusText = `${chat.subscriberCount || chat.subscribers?.length || 0} подписчиков`;
                } else {
                    const otherMember = chat.members.find(m => m !== currentUser);
                    if (otherMember && users[otherMember]) {
                        statusText = users[otherMember].online ? 'в сети' : (users[otherMember].lastSeen || 'был(а) недавно');
                    }
                }
                
                html += `
                    <div class="list-item" onclick="openChat(${chat.id})">
                        <div class="item-avatar">
                            ${chat.avatarImg ? `<img src="${chat.avatarImg}">` : chat.avatar}
                            ${chat.type === 'private' && users[chat.members?.find(m => m !== currentUser)]?.online ? '<span class="item-online"></span>' : ''}
                        </div>
                        <div class="item-info">
                            <div class="item-name-row">
                                <span class="item-name">
                                    ${chat.nickname || chat.name}
                                    ${chat.type === 'channel' ? '<span class="channel-badge">канал</span>' : ''}
                                    ${chat.type === 'group' ? '<span class="group-badge">группа</span>' : ''}
                                </span>
                                <span class="item-time">${lastMsg.time}</span>
                            </div>
                            <div class="item-last-message">
                                <span>${statusText} • ${lastMsg.text.substring(0, 30)}${lastMsg.text.length > 30 ? '...' : ''}</span>
                                ${unread > 0 ? `<span class="item-badge">${unread}</span>` : ''}
                            </div>
                        </div>
                    </div>
                `;
            });
            
            html += `</div>`;
            container.innerHTML = html;
        }
        
        // ============ ПОИСК ============
        window.searchAll = function(query) {
            query = query.toLowerCase().trim();
            const chatsList = document.getElementById('chatsList');
            if (!chatsList) return;
            
            if (!query) {
                showChatsScreen(document.getElementById('mainContainer'));
                return;
            }
            
            let html = '<div class="items-list">';
            
            // Ищем среди пользователей
            const userResults = Object.keys(users).filter(u => 
                u.toLowerCase().includes(query) || 
                users[u].nickname?.toLowerCase().includes(query) ||
                users[u].username?.toLowerCase().includes(query)
            );
            
            if (userResults.length > 0) {
                html += '<div style="color: #8b9aa8; padding: 10px;">Пользователи:</div>';
                userResults.forEach(u => {
                    if (u !== currentUser) {
                        html += `
                            <div class="list-item" onclick="openChatWithUser('${u}')">
                                <div class="item-avatar">
                                    ${users[u].avatarImg ? `<img src="${users[u].avatarImg}">` : users[u].avatar}
                                    ${users[u].online ? '<span class="item-online"></span>' : ''}
                                </div>
                                <div class="item-info">
                                    <div class="item-name">${users[u].nickname || u}</div>
                                    <div class="item-last-message">@${u} • ${users[u].online ? 'в сети' : (users[u].lastSeen || '')}</div>
                                </div>
                            </div>
                        `;
                    }
                });
            }
            
            // Ищем среди чатов
            const chatResults = chats.filter(chat => 
                chat.name.toLowerCase().includes(query) || 
                (chat.nickname && chat.nickname.toLowerCase().includes(query)) ||
                (chat.username && chat.username.toLowerCase().includes(query))
            );
            
            if (chatResults.length > 0) {
                html += '<div style="color: #8b9aa8; padding: 10px;">Чаты:</div>';
                chatResults.forEach(chat => {
                    html += `
                        <div class="list-item" onclick="openChat(${chat.id})">
                            <div class="item-avatar">${chat.avatarImg ? `<img src="${chat.avatarImg}">` : chat.avatar}</div>
                            <div class="item-info">
                                <div class="item-name">${chat.nickname || chat.name}</div>
                                <div class="item-last-message">${chat.username || ''}</div>
                            </div>
                        </div>
                    `;
                });
            }
            
            if (userResults.length === 0 && chatResults.length === 0) {
                html += '<div style="color: #8b9aa8; text-align: center; padding: 20px;">Ничего не найдено</div>';
            }
            
            html += '</div>';
            document.getElementById('mainContainer').innerHTML = html;
        };
        
        window.filterChats = function(filter) {
            currentFilter = filter;
            showChatsScreen(document.getElementById('mainContainer'));
        };
        
        // ============ ЭКРАН ПОСТОВ ============
        function showPostsScreen(container) {
            let html = '<div class="posts-screen" style="display: block;">';
            
            // Форма создания поста
            html += `
                <div class="create-post">
                    <textarea id="newPostText" placeholder="Что у вас нового?" rows="3"></textarea>
                    <div class="create-post-actions">
                        <span class="attach-btn" onclick="document.getElementById('postImageUpload').click()">📷</span>
                        <button class="create-post-btn" onclick="createPost()">Опубликовать</button>
                    </div>
                </div>
            `;
            
            posts.sort((a, b) => new Date('1970/01/01 ' + b.time) - new Date('1970/01/01 ' + a.time));
            
            posts.forEach(post => {
                html += `
                    <div class="post-item">
                        <div class="post-header">
                            <div class="post-avatar">
                                ${post.avatarImg ? `<img src="${post.avatarImg}">` : post.avatar}
                                ${users[post.author]?.online ? '<span class="item-online"></span>' : ''}
                            </div>
                            <div class="post-user-info">
                                <div class="post-username">${post.nickname}</div>
                                <div class="post-nickname">${post.username}</div>
                            </div>
                            <div style="color: #8b9aa8; font-size: 12px;">${post.time}</div>
                        </div>
                        <div class="post-content">
                            <div class="post-text">${post.text}</div>
                            ${post.image ? `<img src="${post.image}" class="post-image" onclick="saveToGallery('${post.image}')">` : ''}
                        </div>
                        <div class="post-actions">
                            <div class="post-action ${post.liked ? 'active' : ''}" onclick="toggleLike(${post.id})">
                                <span>❤️</span> <span>${post.likes}</span>
                            </div>
                            <div class="post-action" onclick="toggleComments(${post.id})">
                                <span>💬</span> <span>${post.comments.length}</span>
                            </div>
                            ${post.image ? `<div class="post-action" onclick="saveToGallery('${post.image}')">💾</div>` : ''}
                        </div>
                        <div class="post-comments" id="comments-${post.id}" style="display: none;">
                            ${post.comments.map(c => `
                                <div class="comment-item">
                                    <span class="comment-author">${c.author}:</span>
                                    <span class="comment-text">${c.text}</span>
                                    <span style="color: #8b9aa8; font-size: 10px; margin-left: auto;">${c.time}</span>
                                </div>
                            `).join('')}
                            <div class="comment-input">
                                <input type="text" id="comment-${post.id}" placeholder="Написать комментарий...">
                                <span class="comment-save" onclick="addComment(${post.id})">➡️</span>
                            </div>
                        </div>
                    </div>
                `;
            });
            
            html += '</div>';
            container.innerHTML = html;
        }
        
        window.createPost = function() {
            const text = document.getElementById('newPostText').value.trim();
            if (!text && !tempPostImage) {
                alert('Напишите текст или добавьте фото');
                return;
            }
            
            const newPost = {
                id: Date.now(),
                author: currentUser,
                nickname: users[currentUser].nickname,
                username: '@' + currentUser,
                avatar: users[currentUser].avatar,
                avatarImg: users[currentUser].avatarImg,
                text: text,
                image: tempPostImage,
                time: getCurrentTime(),
                likes: 0,
                liked: false,
                comments: []
            };
            
            posts.push(newPost);
            tempPostImage = null;
            saveData();
            showPostsScreen(document.getElementById('mainContainer'));
        };
        
        window.addPostImage = function(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    tempPostImage = e.target.result;
                    alert('Фото добавлено к посту!');
                };
                reader.readAsDataURL(input.files[0]);
            }
        };
        
        window.toggleLike = function(postId) {
            const post = posts.find(p => p.id === postId);
            if (post) {
                post.liked = !post.liked;
                post.likes += post.liked ? 1 : -1;
                saveData();
                showPostsScreen(document.getElementById('mainContainer'));
            }
        };
        
        window.toggleComments = function(postId) {
            const commentsDiv = document.getElementById(`comments-${postId}`);
            if (commentsDiv) {
                commentsDiv.style.display = commentsDiv.style.display === 'none' ? 'block' : 'none';
            }
        };
        
        window.addComment = function(postId) {
            const input = document.getElementById(`comment-${postId}`);
            const text = input.value.trim();
            if (!text || !currentUser) return;
            
            const post = posts.find(p => p.id === postId);
            if (post) {
                post.comments.push({
                    author: users[currentUser].nickname || currentUser,
                    text: text,
                    time: getCurrentTime()
                });
                saveData();
                input.value = '';
                showPostsScreen(document.getElementById('mainContainer'));
            }
        };
        
        window.saveToGallery = function(imageUrl) {
            const link = document.createElement('a');
            link.href = imageUrl;
            link.download = 'image.jpg';
            link.click();
            alert('Сохранено в галерею!');
        };
        
        // ============ ЭКРАН КОНТАКТОВ ============
        function showContactsScreen(container) {
            let html = `
                <div class="search-section">
                    <span class="search-icon">🔍</span>
                    <input type="text" class="search-input" placeholder="Поиск контактов" oninput="searchContacts(this.value)">
                </div>
                <div style="padding: 10px 15px;">
                    <button class="auth-btn" onclick="showAddUserModal()" style="padding: 10px;">➕ Добавить контакты</button>
                </div>
                <div class="items-list" id="contactsList">
            `;
            
            const userContacts = users[currentUser]?.contacts || [];
            
            userContacts.forEach(contactName => {
                if (users[contactName]) {
                    html += `
                        <div class="list-item" onclick="openChatWithUser('${contactName}')">
                            <div class="item-avatar">
                                ${users[contactName].avatarImg ? `<img src="${users[contactName].avatarImg}">` : users[contactName].avatar}
                                ${users[contactName].online ? '<span class="item-online"></span>' : ''}
                            </div>
                            <div class="item-info">
                                <div class="item-name-row">
                                    <span class="item-name">${users[contactName].nickname || contactName}</span>
                                </div>
                                <div class="item-last-message">
                                    <span>@${contactName} • ${users[contactName].online ? 'в сети' : (users[contactName].lastSeen || 'был(а) недавно')}</span>
                                </div>
                            </div>
                        </div>
                    `;
                }
            });
            
            html += `</div>`;
            container.innerHTML = html;
        }
        
        // ============ ЭКРАН ПРОФИЛЯ ============
        function showProfileScreen(container) {
            const user = users[currentUser];
            
            container.innerHTML = `
                <div class="profile-screen" style="display: block;">
                    <div class="profile-header" onclick="showAvatarPreview()">
                        <div class="profile-avatar" id="profileAvatar">
                            ${user.avatarImg ? `<img src="${user.avatarImg}">` : user.avatar}
                            <span class="profile-online"></span>
                        </div>
                        <div class="profile-info">
                            <div class="profile-name">${user.nickname || user.username}</div>
                            <div class="profile-phone">${user.phone || 'Номер не добавлен'}</div>
                            <div style="color: #8b9aa8; font-size: 13px;">@${user.username} • в сети</div>
                        </div>
                        <span style="color: #8b9aa8;">›</span>
                    </div>

                    <div class="settings-section">
                        <div class="settings-header">Аккаунт</div>
                        <div class="settings-item" onclick="showChangeAvatar()">
                            <div class="settings-item-left">
                                <div class="settings-icon">🖼️</div>
                                <span>Изменить аватарку</span>
                            </div>
                            <span>›</span>
                        </div>
                        <div class="settings-item" onclick="showChangeNickname()">
                            <div class="settings-item-left">
                                <div class="settings-icon">👤</div>
                                <span>Сменить никнейм</span>
                            </div>
                            <span>${user.nickname || ''}</span>
                        </div>
                        <div class="settings-item" onclick="showChangeUsername()">
                            <div class="settings-item-left">
                                <div class="settings-icon">@</div>
                                <span>Сменить юзернейм</span>
                            </div>
                            <span>${user.username}</span>
                        </div>
                        <div class="settings-item" onclick="showAddPhone()">
                            <div class="settings-item-left">
                                <div class="settings-icon">📱</div>
                                <span>Добавить номер</span>
                            </div>
                            <span>›</span>
                        </div>
                    </div>

                    <div class="settings-section">
                        <div class="settings-header">Настройки</div>
                        <div class="settings-item" onclick="showAddUserModal()">
                            <div class="settings-item-left">
                                <div class="settings-icon">➕</div>
                                <span>Добавить пользователя</span>
                            </div>
                            <span>›</span>
                        </div>
                        <div class="settings-item" onclick="showShareModal()">
                            <div class="settings-item-left">
                                <div class="settings-icon">🔗</div>
                                <span>Поделиться ссылкой</span>
                            </div>
                            <span>›</span>
                        </div>
                        <div class="settings-item" onclick="logout()">
                            <div class="settings-item-left">
                                <div class="settings-icon" style="background: #c45b5b;">🚪</div>
                                <span style="color: #c45b5b;">Выйти из аккаунта</span>
                            </div>
                            <span>›</span>
                        </div>
                    </div>
                </div>
            `;
        }
        
        // ============ РАБОТА С ЧАТАМИ ============
        window.openChat = function(chatId) {
            const chat = chats.find(c => c.id === chatId);
            if (!chat) return;
            
            currentChat = chat;
            
            const headerAvatar = document.getElementById('chatHeaderAvatar');
            headerAvatar.innerHTML = (chat.avatarImg ? `<img src="${chat.avatarImg}">` : chat.avatar) + 
                '<span class="online-indicator" id="chatHeaderOnline"></span>';
            
            if (chat.type === 'private') {
                const otherMember = chat.members.find(m => m !== currentUser);
                if (otherMember && users[otherMember]) {
                    document.getElementById('chatHeaderOnline').style.display = users[otherMember].online ? 'block' : 'none';
                }
            }
            
            document.getElementById('chatHeaderName').innerHTML = `
                ${chat.nickname || chat.name}
                ${chat.type === 'channel' ? '<span class="channel-badge">канал</span>' : ''}
                ${chat.type === 'group' ? '<span class="group-badge">группа</span>' : ''}
            `;
            
            let status = '';
            if (chat.type === 'group') {
                status = `${chat.memberCount || chat.members.length} участников`;
            } else if (chat.type === 'channel') {
                status = `${chat.subscriberCount || chat.subscribers?.length || 0} подписчиков`;
            } else {
                const otherMember = chat.members.find(m => m !== currentUser);
                if (otherMember && users[otherMember]) {
                    status = users[otherMember].online ? 'в сети' : (users[otherMember].lastSeen || 'был(а) недавно');
                }
            }
            document.getElementById('chatHeaderStatus').textContent = status;
            
            const chatMessages = document.getElementById('chatMessages');
            chatMessages.innerHTML = '';
            
            if (messages[chat.id]) {
                messages[chat.id].forEach(msg => {
                    addMessageToChat(msg);
                });
            }
            
            document.getElementById('mainContainer').style.display = 'none';
            document.getElementById('bottomNav').style.display = 'none';
            document.getElementById('chatWindow').style.display = 'flex';
        };
        
        window.openChatWithUser = function(username) {
            let chat = chats.find(c => 
                c.type === 'private' && 
                c.members?.includes(currentUser) && 
                c.members?.includes(username)
            );
            
            if (!chat) {
                chat = {
                    id: Date.now(),
                    name: username,
                    nickname: users[username].nickname || username,
                    username: '@' + username,
                    type: 'private',
                    avatar: users[username].avatar,
                    avatarImg: users[username].avatarImg,
                    members: [currentUser, username],
                    createdBy: currentUser,
                    description: 'Личный чат'
                };
                chats.push(chat);
                messages[chat.id] = [{ username: 'Система', text: 'Чат создан', time: getCurrentTime(), isSystem: true }];
                saveData();
            }
            
            openChat(chat.id);
        };
        
        window.closeChat = function() {
            document.getElementById('chatWindow').style.display = 'none';
            document.getElementById('mainContainer').style.display = 'flex';
            document.getElementById('bottomNav').style.display = 'flex';
            currentChat = null;
        };
        
        function addMessageToChat(msg) {
            const chatMessages = document.getElementById('chatMessages');
            const messageDiv = document.createElement('div');
            
            if (msg.isSystem) {
                messageDiv.className = 'system-message';
                messageDiv.textContent = msg.text;
                chatMessages.appendChild(messageDiv);
                return;
            }
            
            const isMyMessage = currentUser === msg.username;
            messageDiv.className = `message ${isMyMessage ? 'my-message' : 'other-message'}`;
            
            if (!isMyMessage && msg.username !== 'Система') {
                const header = document.createElement('div');
                header.className = 'message-header';
                header.textContent = users[msg.username]?.nickname || msg.username;
                messageDiv.appendChild(header);
            }
            
            if (msg.type === 'sticker') {
                const sticker = document.createElement('div');
                sticker.className = 'sticker';
                sticker.textContent = msg.text;
                messageDiv.appendChild(sticker);
            } else if (msg.type === 'image') {
                const img = document.createElement('img');
                img.src = msg.text;
                img.className = 'message-image';
                img.onclick = () => saveToGallery(msg.text);
                messageDiv.appendChild(img);
            } else if (msg.type === 'poll') {
                const poll = document.createElement('div');
                poll.className = 'poll-message';
                poll.innerHTML = `
                    <div class="poll-question">📊 ${msg.question}</div>
                    ${msg.options.map((opt, i) => `
                        <div class="poll-option" onclick="votePoll(${msg.pollId}, ${i})">
                            <span>${opt}</span>
                            <span class="poll-votes">${msg.votes[i] || 0}</span>
                        </div>
                    `).join('')}
                `;
                messageDiv.appendChild(poll);
            } else {
                const textDiv = document.createElement('div');
                textDiv.textContent = msg.text;
                messageDiv.appendChild(textDiv);
            }
            
            const timeDiv = document.createElement('div');
            timeDiv.className = 'message-time';
            timeDiv.textContent = msg.time;
            messageDiv.appendChild(timeDiv);
            
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }
        
        window.sendChatMessage = function() {
            const input = document.getElementById('chatMessageInput');
            const text = input.value.trim();
            
            if (!text || !currentUser || !currentChat) return;
            
            const time = getCurrentTime();
            const msg = {
                username: currentUser,
                text: text,
                time: time,
                isSystem: false
            };
            
            addMessageToChat(msg);
            
            if (!messages[currentChat.id]) messages[currentChat.id] = [];
            messages[currentChat.id].push(msg);
            
            input.value = '';
            saveData();
        };
        
        // ============ ГОЛОСОВАНИЯ ============
        window.showPollModal = function() {
            if (!currentUser || !currentChat) return;
            document.getElementById('pollModal').style.display = 'flex';
        };
        
        window.sendPoll = function() {
            const question = document.getElementById('pollQuestion').value;
            const option1 = document.getElementById('pollOption1').value;
            const option2 = document.getElementById('pollOption2').value;
            const option3 = document.getElementById('pollOption3').value;
            
            if (!question || !option1 || !option2) {
                alert('Заполните вопрос и хотя бы 2 варианта');
                return;
            }
            
            const options = [option1, option2];
            if (option3) options.push(option3);
            
            const time = getCurrentTime();
            const pollId = Date.now();
            const msg = {
                username: currentUser,
                type: 'poll',
                pollId: pollId,
                question: question,
                options: options,
                votes: new Array(options.length).fill(0),
                time: time,
                isSystem: false
            };
            
            addMessageToChat(msg);
            
            if (!messages[currentChat.id]) messages[currentChat.id] = [];
            messages[currentChat.id].push(msg);
            
            closeModal('pollModal');
            document.getElementById('pollQuestion').value = '';
            document.getElementById('pollOption1').value = '';
            document.getElementById('pollOption2').value = '';
            document.getElementById('pollOption3').value = '';
            saveData();
        };
        
        window.votePoll = function(pollId, optionIndex) {
            for (let chatId in messages) {
                const msg = messages[chatId]?.find(m => m.pollId === pollId);
                if (msg) {
                    msg.votes[optionIndex]++;
                    saveData();
                    if (currentChat && currentChat.id == chatId) {
                        const chatMessages = document.getElementById('chatMessages');
                        chatMessages.innerHTML = '';
                        messages[chatId].forEach(m => addMessageToChat(m));
                    }
                    break;
                }
            }
        };
        
        // ============ ОТПРАВКА СТИКЕРОВ, ЭМОДЗИ, ФОТО ============
        window.showStickers = function() {
            if (!currentUser || !currentChat) return;
            document.getElementById('stickersModal').style.display = 'flex';
        };
        
        window.sendSticker = function(sticker) {
            if (!currentUser || !currentChat) return;
            
            const time = getCurrentTime();
            const msg = {
                username: currentUser,
                text: sticker,
                time: time,
                type: 'sticker',
                isSystem: false
            };
            
            addMessageToChat(msg);
            
            if (!messages[currentChat.id]) messages[currentChat.id] = [];
            messages[currentChat.id].push(msg);
            
            closeModal('stickersModal');
            saveData();
        };
        
        window.showEmoji = function() {
            if (!currentUser || !currentChat) return;
            document.getElementById('emojiModal').style.display = 'flex';
        };
        
        window.sendEmoji = function(emoji) {
            if (!currentUser || !currentChat) return;
            
            const time = getCurrentTime();
            const msg = {
                username: currentUser,
                text: emoji,
                time: time,
                isSystem: false
            };
            
            addMessageToChat(msg);
            
            if (!messages[currentChat.id]) messages[currentChat.id] = [];
            messages[currentChat.id].push(msg);
            
            closeModal('emojiModal');
            saveData();
        };
        
        window.showImageUpload = function() {
            if (!currentUser || !currentChat) return;
            document.getElementById('imageUpload').click();
        };
        
        window.sendImage = function(input) {
            if (!currentUser || !currentChat || !input.files || !input.files[0]) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                const time = getCurrentTime();
                const msg = {
                    username: currentUser,
                    text: e.target.result,
                    time: time,
                    type: 'image',
                    isSystem: false
                };
                
                addMessageToChat(msg);
                
                if (!messages[currentChat.id]) messages[currentChat.id] = [];
                messages[currentChat.id].push(msg);
                
                saveData();
            };
            reader.readAsDataURL(input.files[0]);
        };
        
        // ============ СОЗДАНИЕ ЧАТОВ И КАНАЛОВ ============
        window.showCreateChatModal = function() {
            if (!currentUser) return;
            
            const contactsDiv = document.getElementById('contactsList');
            if (contactsDiv) {
                let html = '';
                const userContacts = users[currentUser]?.contacts || [];
                
                userContacts.forEach(contactName => {
                    if (users[contactName]) {
                        html += `
                            <div style="padding: 8px; margin: 5px 0; background: #2b3b44; border-radius: 10px; cursor: pointer;" onclick="toggleContact('${contactName}')">
                                <input type="checkbox" id="contact_${contactName}" style="margin-right: 10px;">
                                ${users[contactName].nickname || contactName} (@${contactName})
                            </div>
                        `;
                    }
                });
                
                contactsDiv.innerHTML = html;
            }
            
            selectedContacts = [];
            document.getElementById('createModalTitle').textContent = 'Создать чат/канал';
            document.getElementById('chatNameInput').value = '';
            document.getElementById('chatUsernameInput').value = '';
            document.getElementById('chatDescriptionInput').value = '';
            document.getElementById('chatTypeSelect').value = 'chat';
            document.getElementById('createChatModal').style.display = 'flex';
        };
        
        window.toggleContact = function(contactName) {
            const checkbox = document.getElementById(`contact_${contactName}`);
            if (checkbox.checked) {
                selectedContacts.push(contactName);
            } else {
                selectedContacts = selectedContacts.filter(c => c !== contactName);
            }
        };
        
        window.createChat = function() {
            const name = document.getElementById('chatNameInput').value;
            const username = document.getElementById('chatUsernameInput').value;
            const description = document.getElementById('chatDescriptionInput').value;
            const type = document.getElementById('chatTypeSelect').value;
            
            if (!name) {
                alert('Введите название');
                return;
            }
            
            const newChat = {
                id: Date.now(),
                name: name,
                nickname: name,
                username: username || '@' + name.toLowerCase().replace(/\s+/g, ''),
                type: type,
                avatar: type === 'channel' ? '📢' : type === 'group' ? '👥' : '👤',
                avatarImg: null,
                members: [currentUser, ...selectedContacts],
                createdBy: currentUser,
                description: description || '',
                memberCount: type === 'group' ? 1 + selectedContacts.length : undefined,
                subscribers: type === 'channel' ? [currentUser] : undefined,
                subscriberCount: type === 'channel' ? 1 : undefined
            };
            
            chats.push(newChat);
            messages[newChat.id] = [{ username: 'Система', text: 'Чат создан', time: getCurrentTime(), isSystem: true }];
            
            saveData();
            closeModal('createChatModal');
            switchMainScreen('chats');
        };
        
        // ============ НАСТРОЙКИ ЧАТА ============
        window.showChatSettings = function() {
            if (!currentChat) return;
            
            document.getElementById('editChatName').value = currentChat.nickname || currentChat.name;
            document.getElementById('editChatUsername').value = currentChat.username || '';
            document.getElementById('editChatDescription').value = currentChat.description || '';
            document.getElementById('chatAvatarPreview').innerHTML = currentChat.avatarImg ? '🖼️' : currentChat.avatar;
            
            let membersHtml = '';
            const members = currentChat.members || [];
            members.forEach(member => {
                if (member !== currentUser) {
                    membersHtml += `
                        <div style="display: flex; justify-content: space-between; padding: 5px; color: white;">
                            <span>${users[member]?.nickname || member}</span>
                            <button onclick="removeMember('${member}')" style="background: #c45b5b; border: none; color: white; padding: 2px 8px; border-radius: 5px;">❌</button>
                        </div>
                    `;
                }
            });
            document.getElementById('chatMembersList').innerHTML = membersHtml;
            
            document.getElementById('editChatModal').style.display = 'flex';
        };
        
        window.changeChatAvatar = function() {
            document.getElementById('chatAvatarUpload').click();
        };
        
        window.changeChatAvatarFile = function(input) {
            if (!currentChat || !input.files || !input.files[0]) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                currentChat.avatarImg = e.target.result;
                currentChat.avatar = '';
                saveData();
                
                const headerAvatar = document.getElementById('chatHeaderAvatar');
                headerAvatar.innerHTML = `<img src="${e.target.result}"><span class="online-indicator" id="chatHeaderOnline"></span>`;
                
                closeModal('editChatModal');
            };
            reader.readAsDataURL(input.files[0]);
        };
        
        window.addMemberToChat = function() {
            const username = prompt('Введите имя пользователя для добавления:');
            if (username && users[username] && !currentChat.members.includes(username)) {
                currentChat.members.push(username);
                if (currentChat.type === 'group') {
                    currentChat.memberCount = currentChat.members.length;
                } else if (currentChat.type === 'channel') {
                    if (!currentChat.subscribers) currentChat.subscribers = [];
                    currentChat.subscribers.push(username);
                    currentChat.subscriberCount = currentChat.subscribers.length;
                }
                saveData();
                showChatSettings();
            } else {
                alert('Пользователь не найден или уже в чате');
            }
        };
        
        window.removeMember = function(member) {
            if (confirm(`Удалить ${member} из чата?`)) {
                currentChat.members = currentChat.members.filter(m => m !== member);
                if (currentChat.type === 'group') {
                    currentChat.memberCount = currentChat.members.length;
                }
                saveData();
                showChatSettings();
            }
        };
        
        window.saveChatSettings = function() {
            currentChat.nickname = document.getElementById('editChatName').value;
            currentChat.username = document.getElementById('editChatUsername').value;
            currentChat.description = document.getElementById('editChatDescription').value;
            saveData();
            closeModal('editChatModal');
            
            document.getElementById('chatHeaderName').innerHTML = `
                ${currentChat.nickname}
                ${currentChat.type === 'channel' ? '<span class="channel-badge">канал</span>' : ''}
                ${currentChat.type === 'group' ? '<span class="group-badge">группа</span>' : ''}
            `;
        };
        
        // ============ АВТОРИЗАЦИЯ ============
        window.handleLogin = function() {
            const username = document.getElementById('authUsername').value;
            const password = document.getElementById('authPassword').value;
            
            if (users[username] && users[username].password === password) {
                currentUser = username;
                users[username].online = true;
                saveData();
                updateAuthScreen();
            } else {
                alert('Неверный логин или пароль!');
            }
        };
        
        window.showRegister = function() {
            const container = document.getElementById('mainContainer');
            container.innerHTML = `
                <div class="auth-screen" style="display: flex;">
                    <div class="auth-container">
                        <div class="auth-logo">📝</div>
                        <div class="auth-title">Регистрация</div>
                        <input type="text" class="auth-input" id="regUsername" placeholder="Имя пользователя">
                        <input type="text" class="auth-input" id="regNickname" placeholder="Ваше имя">
                        <input type="password" class="auth-input" id="regPassword" placeholder="Пароль">
                        <input type="password" class="auth-input" id="regConfirmPassword" placeholder="Повторите пароль">
                        <button class="auth-btn" onclick="handleRegister()">Зарегистрироваться</button>
                        <button class="auth-btn auth-switch-btn" onclick="updateAuthScreen()">Назад</button>
                    </div>
                </div>
            `;
        };
        
        window.handleRegister = function() {
            const username = document.getElementById('regUsername').value;
            const nickname = document.getElementById('regNickname').value;
            const password = document.getElementById('regPassword').value;
            const confirm = document.getElementById('regConfirmPassword').value;
            
            if (!username || !password || !nickname) {
                alert('Заполните все поля!');
                return;
            }
            
            if (password !== confirm) {
                alert('Пароли не совпадают!');
                return;
            }
            
            if (users[username]) {
                alert('Пользователь уже существует!');
                return;
            }
            
            users[username] = {
                password: password,
                username: username,
                nickname: nickname,
                phone: '',
                avatar: '👤',
                avatarImg: null,
                contacts: [],
                online: true,
                lastSeen: 'online'
            };
            
            saveData();
            alert('Регистрация успешна! Теперь войдите.');
            updateAuthScreen();
        };
        
        window.logout = function() {
            if (confirm('Вы уверены, что хотите выйти?')) {
                if (currentUser) {
                    users[currentUser].online = false;
                    users[currentUser].lastSeen = 'только что';
                }
                currentUser = null;
                currentChat = null;
                saveData();
                updateAuthScreen();
            }
        };
        
        // ============ ДОБАВЛЕНИЕ РЕАЛЬНЫХ ЛЮДЕЙ ============
        window.showAddUserModal = function() {
            document.getElementById('addUserModal').style.display = 'flex';
        };
        
        window.addNewUser = function() {
            const username = document.getElementById('newUserName').value;
            const password = document.getElementById('newUserPassword').value;
            const nickname = document.getElementById('newUserNickname').value;
            
            if (!username || !password) {
                alert('Заполните имя пользователя и пароль');
                return;
            }
            
            if (users[username]) {
                alert('Пользователь уже существует');
                return;
            }
            
            users[username] = {
                password: password,
                username: username,
                nickname: nickname || username,
                phone: '',
                avatar: '👤',
                avatarImg: null,
                contacts: [currentUser],
                online: false,
                lastSeen: 'никогда'
            };
            
            if (!users[currentUser].contacts) users[currentUser].contacts = [];
            users[currentUser].contacts.push(username);
            
            saveData();
            alert('Пользователь добавлен!');
            closeModal('addUserModal');
            document.getElementById('newUserName').value = '';
            document.getElementById('newUserPassword').value = '';
            document.getElementById('newUserNickname').value = '';
        };
        
        // ============ НАСТРОЙКИ ПРОФИЛЯ ============
        window.showAvatarPreview = function() {
            if (!currentUser) return;
            const user = users[currentUser];
            const preview = document.getElementById('previewAvatar');
            preview.innerHTML = user.avatarImg ? `<img src="${user.avatarImg}">` : user.avatar;
            document.getElementById('avatarPreviewModal').style.display = 'flex';
        };
        
        window.showChatAvatarPreview = function() {
            if (!currentChat) return;
            const preview = document.getElementById('previewAvatar');
            preview.innerHTML = currentChat.avatarImg ? `<img src="${currentChat.avatarImg}">` : currentChat.avatar;
            document.getElementById('avatarPreviewModal').style.display = 'flex';
        };
        
        window.showChangeAvatar = function() {
            if (!currentUser) return;
            
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = 'image/*';
            input.onchange = function(e) {
                if (e.target.files && e.target.files[0]) {
                    const reader = new FileReader();
                    reader.onload = function(ev) {
                        users[currentUser].avatarImg = ev.target.result;
                        users[currentUser].avatar = '';
                        saveData();
                        updateAuthScreen();
                    };
                    reader.readAsDataURL(e.target.files[0]);
                }
            };
            input.click();
        };
        
        window.showChangeNickname = function() {
            if (!currentUser) return;
            const newNickname = prompt('Введите новый никнейм:', users[currentUser].nickname);
            if (newNickname && newNickname.trim()) {
                users[currentUser].nickname = newNickname.trim();
                saveData();
                updateAuthScreen();
            }
        };
        
        window.showChangeUsername = function() {
            if (!currentUser) return;
            const newUsername = prompt('Введите новый юзернейм:', users[currentUser].username);
            if (newUsername && newUsername.trim() && !users[newUsername]) {
                const oldUsername = users[currentUser].username;
                users[newUsername] = users[currentUser];
                delete users[oldUsername];
                users[newUsername].username = newUsername;
                if (currentUser === oldUsername) currentUser = newUsername;
                saveData();
                updateAuthScreen();
            } else {
                alert('Юзернейм занят или некорректен');
            }
        };
        
        window.showAddPhone = function() {
            if (!currentUser) return;
            const phone = prompt('Введите номер телефона:', users[currentUser].phone || '+7');
            if (phone !== null) {
                users[currentUser].phone = phone;
                saveData();
                updateAuthScreen();
            }
        };
        
        // ============ ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ ============
        function getCurrentTime() {
            const now = new Date();
            return `${now.getHours().toString().padStart(2,'0')}:${now.getMinutes().toString().padStart(2,'0')}`;
        }
        
        window.closeModal = function(modalId) {
            document.getElementById(modalId).style.display = 'none';
        };
        
        window.onclick = function(event) {
            if (event.target.classList.contains('modal')) {
                event.target.style.display = 'none';
            }
        };
        
        window.addEventListener('beforeunload', function() {
            if (currentUser) {
                users[currentUser].online = false;
                users[currentUser].lastSeen = 'только что';
                saveData();
            }
        });
    </script>
</body>
</html>
