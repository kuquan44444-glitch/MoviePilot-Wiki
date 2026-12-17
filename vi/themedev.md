---
title: Phong cách chủ đề
description: Phát triển chủ đề cá nhân hóa CSS tùy chỉnh
published: 1
date: 2026-12-17T09:13:00.000Z
tags: Tiếng Việt
editor: markdown
dateCreated: 2024-05-30T09:54:41.319Z
---

# Phong cách chủ đề

> CSS bổ sung chủ yếu dùng trang web thường và PWA. App iOS chính thức dùng điều hướng gốc và cài đặt chủ đề giới hạn, không cung cấp lối vào kiểu bổ sung tương tự. Khi sau nâng cấp hiển thị bất thường trước dừng dùng CSS tùy chỉnh xử lý sự cố, không trực tiếp viết lại trang sản phẩm.
{.is-info}


1. Tham khảo mã sau, phát triển tập lệnh CSS cá nhân hóa:
> CSS này chỉ là ví dụ, chưa duy trì liên tục, có thể không thích ứng MoviePilot phiên bản mới nhất.
{.is-warning}

```css
html {
    background-image: url(https://api.dujin.org/bing/1920.php);
    background-attachment: fixed;
    background-size: cover;
    height: 100%;
}
html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    overflow: auto; /* Cho phép cuộn */
}
html::before {
    content: "";
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    -webkit-backdrop-filter: blur(8px);
    backdrop-filter: blur(8px);
    pointer-events: none;
}
body {
    background: none !important;
}
body, #app, .v-application {
    height: 100% !important;
    min-height: initial !important;
}
.layout-wrapper {
    height: 100%;
    overflow: auto;
}
::-webkit-scrollbar-thumb {
    background: rgba(var(--v-theme-perfect-scrollbar-thumb),0.7) !important;
}
::-webkit-scrollbar-thumb:hover {
    background: #a1a1a1aa !important;
}
/*
.v-theme--light {
    --v-theme-background: 244,245,250,0.3;
    --v-theme-surface: 255,255,255,0.3;
}
.v-theme--dark {
    --v-theme-background: 17,24,39,0.3;
    --v-theme-surface: 22,29,44,0.3;
}
.v-theme--purple {
    --v-theme-background: 40,36,61,0.3;
    --v-theme-surface: 49,45,75,0.3;
}
.v-theme--light, .v-theme--dark, .v-theme--purple {
    --v-theme-primary: 110,102,237,0.8;
    --v-theme-primary: 87,76,255,0.8;
}
*/
.v-application {
    
}
.v-application, .v-card--variant-elevated .v-list {
    background: none !important;
}
.layout-nav-type-vertical .layout-vertical-nav {
    background: rgba(var(--v-theme-background),0.2);
}
.v-card {
    background: rgba(var(--v-theme-background),0.2);
}
.v-dialog .v-card {
    background: rgba(var(--v-theme-background),0.4);
}
.v-list-item {
    background: rgba(var(--v-theme-background),0.2);
}
.v-field--variant-solo, .v-field--variant-solo-filled, .v-field--variant-solo-inverted {
    background: rgba(var(--v-theme-surface),0.5);
}
.v-toolbar {
    background: rgba(var(--v-table-header-background),0.2) !important;
}
.v-list {
    background: rgba(var(--v-theme-surface),0.2) !important;
}
.v-application .fc {
    background: rgba(var(--v-theme-surface),0.2);
}
.v-application .fc .fc-scrollgrid-section-sticky > * {
    background: rgba(var(--v-theme-surface),0.1) !important;
}
.navbar-blur.layout-navbar .navbar-content-container {
    background: none !important;
}
.v-table {
    background: none !important;
}
.v-data-table th {
    background: rgba(var(--v-table-header-background),0.3)!important;
}
.v-data-table td {
    background: rgba(var(--v-theme-surface),0.3) !important;
}
.v-skeleton-loader {
    background: rgba(var(--v-theme-surface),0.1) !important;
}
.bg-primary {
    background-color: rgb(var(--v-theme-primary),0.5) !important;
}
```

2. Bấm biểu tượng chuyển chủ đề góc trên bên phải MoviePilot chọn `Tùy chỉnh`, và điền CSS trên, sau khi lưu làm mới kiểm tra hiệu quả.
3. Nếu vì lỗi CSS dẫn tới UI hỗn loạn, khi không hủy CSS tùy chỉnh được, qua công cụ nhà phát triển trình duyệt, loại bỏ thẻ `<style>` sinh trong `head`, vào lại chủ đề tùy chỉnh rồi xóa trống lưu là được.
