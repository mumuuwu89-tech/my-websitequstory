[ARCHITECTURE.md](https://github.com/user-attachments/files/31204057/ARCHITECTURE.md)
# เว็บไซต์เพื่อการศึกษา - Architecture Overview

## System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        browser["🌐 Web Browser"]
        viewport["📱 Responsive Viewport<br/>Device: Mobile/Tablet/Desktop"]
    end

    subgraph "HTML/CSS Layer"
        html["📄 HTML Document<br/>Language: Thai"]
        meta["🔧 Meta Tags<br/>Charset: UTF-8<br/>Viewport Config"]
        styles["🎨 CSS Styles<br/>Responsive Design<br/>Full Screen Layout"]
    end

    subgraph "Container Layer"
        canva["📦 Canva Container<br/>Full Height Viewport<br/>Position: Relative"]
        iframe["🖼️ IFrame Element<br/>Full Screen<br/>No Border"]
    end

    subgraph "External Services"
        canva_service["☁️ Canva Service<br/>Design Hosting<br/>Lazy Loading<br/>Embedded Content"]
        design["🎭 Canva Design<br/>ID: DAHOUiyltGw<br/>Share Link"]
    end

    subgraph "Features"
        responsive["✅ Responsive Design<br/>0 Margin/Padding<br/>100% Width<br/>Min-height: 100vh"]
        performance["⚡ Performance<br/>Lazy Loading<br/>Optimized Layout"]
        accessibility["♿ Accessibility<br/>Fullscreen Support<br/>No Scrollbars"]
    end

    browser --> viewport
    viewport --> html
    html --> meta
    html --> styles
    html --> canva
    meta --> responsive
    styles --> responsive
    canva --> iframe
    iframe --> canva_service
    canva_service --> design
    responsive --> performance
    responsive --> accessibility
