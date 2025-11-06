# Core Web Vitals & Performance Optimization Complete Guide

## Table of Contents
- [Introduction to Core Web Vitals](#introduction-to-core-web-vitals)
- [Largest Contentful Paint (LCP)](#largest-contentful-paint-lcp)
- [First Input Delay (FID) & Interaction to Next Paint (INP)](#first-input-delay-fid--interaction-to-next-paint-inp)
- [Cumulative Layout Shift (CLS)](#cumulative-layout-shift-cls)
- [Performance Measurement Tools](#performance-measurement-tools)
- [Optimization Strategies](#optimization-strategies)
- [Advanced Performance Techniques](#advanced-performance-techniques)
- [Real-World Implementation](#real-world-implementation)
- [Monitoring & Maintenance](#monitoring--maintenance)

## Introduction to Core Web Vitals

### What are Core Web Vitals?
Core Web Vitals are a set of specific metrics that Google considers essential for a webpage's user experience. They measure loading performance, interactivity, and visual stability.

### The Three Core Metrics

| Metric | What it Measures | Good Threshold | Poor Threshold |
|--------|------------------|----------------|----------------|
| **LCP** (Largest Contentful Paint) | Loading performance | ≤ 2.5s | > 4.0s |
| **FID** (First Input Delay) | Interactivity | ≤ 100ms | > 300ms |
| **CLS** (Cumulative Layout Shift) | Visual stability | ≤ 0.1 | > 0.25 |

### Why Core Web Vitals Matter
- **User Experience**: Direct impact on how users perceive your site
- **SEO Ranking**: Google uses Core Web Vitals as ranking signals
- **Business Metrics**: Better performance = higher conversion rates
- **User Retention**: Fast sites keep users engaged longer

### Additional Web Vitals
- **INP** (Interaction to Next Paint) - Replacing FID
- **TBT** (Total Blocking Time)
- **FCP** (First Contentful Paint)
- **TTI** (Time to Interactive)

## Largest Contentful Paint (LCP)

### What is LCP?
LCP measures when the largest content element in the viewport becomes visible to the user.

### Elements Considered for LCP
- `<img>` elements
- `<image>` inside `<svg>`
- `<video>` elements (poster image)
- Elements with background images (`url()`)
- Block-level elements containing text nodes

### Measuring LCP

#### Using JavaScript Performance Observer
```javascript
// LCP Measurement
class LCPTracker {
    constructor() {
        this.lcpValue = 0;
        this.lcpElement = null;
        this.init();
    }

    init() {
        // Create Performance Observer for LCP
        const lcpObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            const lastEntry = entries[entries.length - 1];
            
            this.lcpValue = lastEntry.renderTime || lastEntry.loadTime;
            this.lcpElement = lastEntry.element;
            
            console.log('LCP:', this.lcpValue);
            console.log('LCP Element:', this.lcpElement);
            
            this.sendToAnalytics();
        });

        // Start observing
        lcpObserver.observe({
            entryTypes: ['largest-contentful-paint']
        });

        // Also track LCP candidate changes
        this.trackLCPCandidates();
    }

    trackLCPCandidates() {
        // Additional tracking for LCP element changes
        new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            console.log('LCP Candidate Changes:', entries);
        }).observe({
            entryTypes: ['largest-contentful-paint']
        });
    }

    sendToAnalytics() {
        // Send to your analytics service
        if (window.gtag) {
            gtag('event', 'LCP', {
                'event_category': 'Web Vitals',
                'value': Math.round(this.lcpValue),
                'non_interaction': true
            });
        }
    }
}

// Initialize LCP tracking
const lcpTracker = new LCPTracker();
```

#### Using web-vitals Library
```javascript
import {getLCP} from 'web-vitals';

getLCP((metric) => {
    console.log('LCP:', metric.value);
    console.log('LCP Element:', metric.entries[0].element);
    
    // Send to analytics
    sendToAnalytics('LCP', metric.value);
});

function sendToAnalytics(metricName, value) {
    const body = JSON.stringify({
        metricName: metricName,
        value: Math.round(value),
        page: window.location.pathname,
        timestamp: Date.now()
    });
    
    navigator.sendBeacon('/api/analytics', body);
}
```

### LCP Optimization Strategies

#### 1. Optimize Images (Biggest Impact)
```javascript
// Image optimization utility
class ImageOptimizer {
    constructor() {
        this.supportedFormats = this.detectSupportedFormats();
    }

    detectSupportedFormats() {
        return {
            webp: this.checkWebPSupport(),
            avif: this.checkAVIFSupport(),
            jpegxl: this.checkJPEGXLSupport()
        };
    }

    checkWebPSupport() {
        const canvas = document.createElement('canvas');
        return canvas.toDataURL('image/webp').indexOf('data:image/webp') === 0;
    }

    checkAVIFSupport() {
        return new Promise((resolve) => {
            const img = new Image();
            img.onload = () => resolve(true);
            img.onerror = () => resolve(false);
            img.src = 'data:image/avif;base64,AAAAIGZ0eXBhdmlmAAAAAGF2aWZtaWYxbWlhZk1BMUIAAADybWV0YQAAAAAAAAAoaGRscgAAAAAAAAAAcGljdAAAAAAAAAAAAAAAAGxpYmF2aWYAAAAADnBpdG0AAAAAAAEAAAAeaWxvYwAAAABEAAABAAEAAAABAAABGgAAAB0AAAAoaWluZgAAAAAAAQAAABppbmZlAgAAAAABAABhdjAxQ29sb3IAAAAAamlwcnAAAABLaXBjbwAAABRpc3BlAAAAAAAAAAIAAAACAAAAEHBpeGkAAAAAAwgICAAAAAxhdjFDgQ0MAAAAABNjb2xybmNseAACAAIAAYAAAAAXaXBtYQAAAAAAAAABAAEEAQKDBAAAACVtZGF0EgAKCBgANogQEAwgMgwf8AAAWAAAAAACQacS+MLrSoSg=';
        });
    }

    // Optimize image loading
    optimizeImage(imgElement) {
        const src = imgElement.getAttribute('src');
        const srcset = imgElement.getAttribute('srcset');
        
        if (this.supportedFormats.webp) {
            this.convertToWebP(imgElement, src, srcset);
        }
        
        this.applyLazyLoading(imgElement);
        this.setDimensions(imgElement);
    }

    convertToWebP(imgElement, originalSrc, originalSrcset) {
        if (originalSrc && !originalSrc.includes('.webp')) {
            const webpSrc = originalSrc.replace(/\.(jpg|jpeg|png)$/, '.webp');
            imgElement.setAttribute('src', webpSrc);
        }

        if (originalSrcset) {
            const webpSrcset = originalSrcset.replace(/\.(jpg|jpeg|png)/g, '.webp');
            imgElement.setAttribute('srcset', webpSrcset);
        }
    }

    applyLazyLoading(imgElement) {
        if ('loading' in HTMLImageElement.prototype) {
            imgElement.setAttribute('loading', 'lazy');
        } else {
            // Fallback to Intersection Observer
            this.lazyLoadWithObserver(imgElement);
        }
    }

    lazyLoadWithObserver(imgElement) {
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const img = entry.target;
                    img.src = img.dataset.src;
                    observer.unobserve(img);
                }
            });
        });

        imgElement.dataset.src = imgElement.src;
        imgElement.removeAttribute('src');
        observer.observe(imgElement);
    }

    setDimensions(imgElement) {
        if (!imgElement.hasAttribute('width') || !imgElement.hasAttribute('height')) {
            // Calculate and set dimensions to prevent layout shifts
            const naturalWidth = imgElement.naturalWidth;
            const naturalHeight = imgElement.naturalHeight;
            
            if (naturalWidth && naturalHeight) {
                const aspectRatio = (naturalHeight / naturalWidth) * 100;
                imgElement.setAttribute('width', naturalWidth);
                imgElement.setAttribute('height', naturalHeight);
                
                // Add CSS for aspect ratio
                imgElement.style.aspectRatio = `${naturalWidth} / ${naturalHeight}`;
            }
        }
    }
}

// Usage
const optimizer = new ImageOptimizer();
document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('img').forEach(img => {
        optimizer.optimizeImage(img);
    });
});
```

#### 2. Server Response Optimization
```javascript
// Resource loading optimizer
class ResourceOptimizer {
    constructor() {
        this.criticalResources = [];
        this.nonCriticalResources = [];
    }

    // Preload critical resources
    preloadCriticalResources() {
        const criticalUrls = [
            '/css/critical.css',
            '/fonts/important-font.woff2',
            '/images/hero-image.jpg'
        ];

        criticalUrls.forEach(url => {
            const link = document.createElement('link');
            link.rel = 'preload';
            link.href = url;
            link.as = this.getResourceType(url);
            document.head.appendChild(link);
        });
    }

    getResourceType(url) {
        if (url.endsWith('.css')) return 'style';
        if (url.endsWith('.js')) return 'script';
        if (url.endsWith('.woff2')) return 'font';
        if (url.match(/\.(jpg|jpeg|png|webp|avif)$/)) return 'image';
        return 'fetch';
    }

    // Defer non-critical JavaScript
    deferNonCriticalJS() {
        const scripts = document.querySelectorAll('script[src]');
        
        scripts.forEach(script => {
            if (!script.hasAttribute('defer') && 
                !script.hasAttribute('async') &&
                !this.isCriticalScript(script.src)) {
                script.defer = true;
            }
        });
    }

    isCriticalScript(src) {
        const criticalScripts = [
            'critical.js',
            'analytics.js',
            'web-vitals.js'
        ];
        
        return criticalScripts.some(critical => src.includes(critical));
    }

    // Optimize third-party resources
    optimizeThirdParty() {
        this.lazyLoadThirdParty();
        this.useServiceWorkerForThirdParty();
    }

    lazyLoadThirdParty() {
        // Lazy load analytics, ads, etc.
        const thirdPartyScripts = [
            { src: 'https://www.google-analytics.com/analytics.js', loadTime: 'idle' },
            { src: 'https://connect.facebook.net/en_US/sdk.js', loadTime: 'interaction' }
        ];

        thirdPartyScripts.forEach(config => {
            if (config.loadTime === 'idle') {
                this.loadOnIdle(config.src);
            } else if (config.loadTime === 'interaction') {
                this.loadOnInteraction(config.src);
            }
        });
    }

    loadOnIdle(url) {
        if ('requestIdleCallback' in window) {
            requestIdleCallback(() => this.loadScript(url));
        } else {
            setTimeout(() => this.loadScript(url), 2000);
        }
    }

    loadOnInteraction(url) {
        const events = ['click', 'scroll', 'keydown', 'touchstart'];
        const loadScriptOnce = () => {
            this.loadScript(url);
            events.forEach(event => {
                document.removeEventListener(event, loadScriptOnce);
            });
        };

        events.forEach(event => {
            document.addEventListener(event, loadScriptOnce, { once: true });
        });
    }

    loadScript(url) {
        const script = document.createElement('script');
        script.src = url;
        script.async = true;
        document.head.appendChild(script);
    }
}

// Initialize optimization
const resourceOptimizer = new ResourceOptimizer();
document.addEventListener('DOMContentLoaded', () => {
    resourceOptimizer.preloadCriticalResources();
    resourceOptimizer.deferNonCriticalJS();
    resourceOptimizer.optimizeThirdParty();
});
```

#### 3. Server-Side Optimization
```javascript
// Server timing and optimization tracking
class ServerTimingTracker {
    constructor() {
        this.serverTiming = {};
        this.init();
    }

    init() {
        this.parseServerTiming();
        this.trackResourceTiming();
    }

    parseServerTiming() {
        // Parse Server-Timing header if available
        performance.getEntriesByType('navigation').forEach(entry => {
            if (entry.serverTiming) {
                entry.serverTiming.forEach(timing => {
                    this.serverTiming[timing.name] = timing;
                });
            }
        });
    }

    trackResourceTiming() {
        // Track all resource loading times
        const resources = performance.getEntriesByType('resource');
        
        resources.forEach(resource => {
            const timingData = {
                name: resource.name,
                duration: resource.duration,
                size: resource.transferSize,
                protocol: resource.nextHopProtocol
            };
            
            this.analyzeResourceTiming(timingData);
        });
    }

    analyzeResourceTiming(timingData) {
        // Identify slow resources
        if (timingData.duration > 1000) {
            console.warn('Slow resource detected:', timingData);
            this.reportSlowResource(timingData);
        }

        // Analyze protocol performance
        if (timingData.protocol === 'http/1.1' && timingData.duration > 500) {
            console.warn('Consider HTTP/2 for:', timingData.name);
        }
    }

    reportSlowResource(timingData) {
        // Report to analytics
        if (window.gtag) {
            gtag('event', 'slow_resource', {
                'event_category': 'performance',
                'event_label': timingData.name,
                'value': Math.round(timingData.duration),
                'non_interaction': true
            });
        }
    }
}

new ServerTimingTracker();
```

## First Input Delay (FID) & Interaction to Next Paint (INP)

### What is FID?
FID measures the time from when a user first interacts with your site to when the browser is able to respond to that interaction.

### What is INP?
INP is the new metric replacing FID, measuring the latency of all user interactions during the page lifecycle.

### Measuring FID & INP

#### Using Performance Observer
```javascript
// FID and INP Tracking
class InteractivityTracker {
    constructor() {
        this.fidValue = null;
        this.inpValue = null;
        this.interactionEntries = [];
        this.init();
    }

    init() {
        this.trackFID();
        this.trackINP();
        this.trackLongTasks();
    }

    trackFID() {
        const fidObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => {
                this.fidValue = entry.processingStart - entry.startTime;
                console.log('FID:', this.fidValue);
                this.sendToAnalytics('FID', this.fidValue);
            });
        });

        fidObserver.observe({
            type: 'first-input',
            buffered: true
        });
    }

    trackINP() {
        const inpObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            
            entries.forEach(entry => {
                this.interactionEntries.push(entry);
                
                // Calculate INP (worst interaction in 98th percentile)
                this.calculateINP();
            });
        });

        inpObserver.observe({
            type: 'event',
            buffered: true,
            durationThreshold: 0 // Capture all events
        });
    }

    calculateINP() {
        if (this.interactionEntries.length === 0) return;

        // Sort by duration and get 98th percentile
        const sortedEntries = this.interactionEntries
            .map(entry => entry.duration)
            .sort((a, b) => a - b);
        
        const index = Math.floor(sortedEntries.length * 0.98);
        this.inpValue = sortedEntries[index];
        
        console.log('INP:', this.inpValue);
        this.sendToAnalytics('INP', this.inpValue);
    }

    trackLongTasks() {
        const longTaskObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            
            entries.forEach(entry => {
                console.warn('Long task detected:', entry.duration);
                this.analyzeLongTask(entry);
            });
        });

        longTaskObserver.observe({
            entryTypes: ['longtask']
        });
    }

    analyzeLongTask(task) {
        // Identify what caused the long task
        console.log('Long task details:', {
            duration: task.duration,
            startTime: task.startTime,
            attribution: task.attribution
        });

        // Report to analytics
        this.sendToAnalytics('long_task', task.duration);
    }

    sendToAnalytics(metric, value) {
        const body = JSON.stringify({
            metric: metric,
            value: Math.round(value),
            timestamp: Date.now(),
            userAgent: navigator.userAgent
        });

        navigator.sendBeacon('/api/performance', body);
    }
}

new InteractivityTracker();
```

### FID/INP Optimization Strategies

#### 1. JavaScript Optimization
```javascript
// JavaScript performance optimizer
class JSOptimizer {
    constructor() {
        this.longTasks = [];
        this.init();
    }

    init() {
        this.breakLongTasks();
        this.optimizeEventHandlers();
        this.deferNonCriticalJS();
    }

    breakLongTasks() {
        // Use setTimeout to break up long tasks
        const originalSetTimeout = window.setTimeout;
        window.setTimeout = (callback, delay, ...args) => {
            return originalSetTimeout(() => {
                const start = performance.now();
                callback(...args);
                const duration = performance.now() - start;
                
                if (duration > 50) {
                    console.warn('Long callback detected:', duration);
                }
            }, delay);
        };
    }

    optimizeEventHandlers() {
        // Debounce and throttle event handlers
        this.setupOptimizedScroll();
        this.setupOptimizedResize();
        this.setupOptimizedInput();
    }

    setupOptimizedScroll() {
        let scrollTimeout;
        window.addEventListener('scroll', () => {
            clearTimeout(scrollTimeout);
            scrollTimeout = setTimeout(() => {
                // Actual scroll handling logic
                this.handleScroll();
            }, 10);
        }, { passive: true });
    }

    setupOptimizedResize() {
        let resizeTimeout;
        window.addEventListener('resize', () => {
            clearTimeout(resizeTimeout);
            resizeTimeout = setTimeout(() => {
                this.handleResize();
            }, 100);
        });
    }

    setupOptimizedInput() {
        // Optimize search inputs
        const searchInputs = document.querySelectorAll('input[type="search"]');
        searchInputs.forEach(input => {
            this.debounceInput(input, (value) => {
                this.performSearch(value);
            }, 300);
        });
    }

    debounceInput(input, callback, delay) {
        let timeout;
        input.addEventListener('input', (e) => {
            clearTimeout(timeout);
            timeout = setTimeout(() => {
                callback(e.target.value);
            }, delay);
        });
    }

    deferNonCriticalJS() {
        // Defer non-critical JavaScript execution
        const nonCriticalTasks = [
            this.initializeAnalytics.bind(this),
            this.loadSocialWidgets.bind(this),
            this.initializeChatWidget.bind(this)
        ];

        if ('requestIdleCallback' in window) {
            requestIdleCallback(() => {
                nonCriticalTasks.forEach(task => task());
            });
        } else {
            setTimeout(() => {
                nonCriticalTasks.forEach(task => task());
            }, 5000);
        }
    }

    initializeAnalytics() {
        // Initialize analytics after main thread is free
        if (window.ga) {
            ga('create', 'UA-XXXXX-Y', 'auto');
        }
    }

    loadSocialWidgets() {
        // Load social media widgets after main content
        const socialScripts = [
            'https://platform.twitter.com/widgets.js',
            'https://www.facebook.com/plugins/page.js'
        ];

        socialScripts.forEach(src => {
            const script = document.createElement('script');
            script.src = src;
            script.async = true;
            document.body.appendChild(script);
        });
    }

    initializeChatWidget() {
        // Load chat widget on user interaction
        let chatLoaded = false;
        
        const loadChat = () => {
            if (chatLoaded) return;
            
            const chatScript = document.createElement('script');
            chatScript.src = '/chat-widget.js';
            document.body.appendChild(chatScript);
            chatLoaded = true;
            
            // Remove event listeners after loading
            ['click', 'scroll', 'keydown'].forEach(event => {
                document.removeEventListener(event, loadChat);
            });
        };

        // Load on any user interaction
        ['click', 'scroll', 'keydown'].forEach(event => {
            document.addEventListener(event, loadChat, { once: true });
        });
    }

    // Web Worker for heavy computations
    offloadHeavyWork() {
        if (window.Worker) {
            const worker = new Worker('/js/heavy-computation-worker.js');
            
            worker.postMessage({ data: largeDataSet });
            
            worker.onmessage = (e) => {
                this.processWorkerResult(e.data);
            };
        } else {
            // Fallback to chunked processing
            this.processInChunks(largeDataSet);
        }
    }

    processInChunks(data, chunkSize = 1000) {
        let index = 0;
        
        const processChunk = () => {
            const chunk = data.slice(index, index + chunkSize);
            this.processDataChunk(chunk);
            
            index += chunkSize;
            
            if (index < data.length) {
                setTimeout(processChunk, 0);
            }
        };
        
        processChunk();
    }
}

new JSOptimizer();
```

#### 2. Main Thread Optimization
```javascript
// Main thread monitoring and optimization
class MainThreadOptimizer {
    constructor() {
        this.blockingTime = 0;
        this.longTasks = [];
        this.init();
    }

    init() {
        this.monitorMainThread();
        this.optimizeAnimationFrames();
        this.setupMemoryMonitoring();
    }

    monitorMainThread() {
        const observer = new PerformanceObserver((list) => {
            list.getEntries().forEach(entry => {
                if (entry.entryType === 'longtask') {
                    this.blockingTime += entry.duration;
                    this.longTasks.push(entry);
                    
                    console.warn(`Long task: ${entry.duration}ms`);
                    this.analyzeTaskOrigin(entry);
                }
            });
        });

        observer.observe({ entryTypes: ['longtask'] });
    }

    analyzeTaskOrigin(task) {
        // Try to identify what caused the long task
        if (task.attribution && task.attribution.length > 0) {
            const attribution = task.attribution[0];
            console.log('Task attribution:', attribution);
            
            if (attribution.scriptURL) {
                this.reportProblematicScript(attribution.scriptURL);
            }
        }
    }

    reportProblematicScript(scriptUrl) {
        // Report to analytics
        fetch('/api/performance/issues', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                type: 'long_task',
                script: scriptUrl,
                timestamp: Date.now()
            })
        });
    }

    optimizeAnimationFrames() {
        // Optimize requestAnimationFrame usage
        let lastTime = 0;
        const fps = 60;
        const frameTime = 1000 / fps;
        
        const optimizedRAF = (callback) => {
            const currentTime = performance.now();
            const delta = currentTime - lastTime;
            
            if (delta > frameTime) {
                lastTime = currentTime;
                callback(currentTime);
            } else {
                requestAnimationFrame(() => optimizedRAF(callback));
            }
        };
        
        // Replace rAF with optimized version for non-critical animations
        this.patchRequestAnimationFrame(optimizedRAF);
    }

    patchRequestAnimationFrame(optimizedRAF) {
        const originalRAF = window.requestAnimationFrame;
        
        window.requestAnimationFrame = (callback) => {
            // Use optimized version for specific cases
            if (this.isNonCriticalAnimation()) {
                return optimizedRAF(callback);
            } else {
                return originalRAF(callback);
            }
        };
    }

    isNonCriticalAnimation() {
        // Determine if animation is non-critical
        return document.visibilityState === 'hidden' ||
               !document.hasFocus();
    }

    setupMemoryMonitoring() {
        if ('memory' in performance) {
            setInterval(() => {
                const memory = performance.memory;
                console.log('Memory usage:', {
                    used: Math.round(memory.usedJSHeapSize / 1048576) + 'MB',
                    total: Math.round(memory.totalJSHeapSize / 1048576) + 'MB',
                    limit: Math.round(memory.jsHeapSizeLimit / 1048576) + 'MB'
                });
                
                if (memory.usedJSHeapSize > memory.jsHeapSizeLimit * 0.8) {
                    this.handleMemoryPressure();
                }
            }, 10000);
        }
    }

    handleMemoryPressure() {
        console.warn('High memory usage detected');
        
        // Clear caches
        if (window.caches) {
            caches.keys().then(cacheNames => {
                cacheNames.forEach(name => {
                    if (name.includes('temp')) {
                        caches.delete(name);
                    }
                });
            });
        }
        
        // Force garbage collection (if available)
        if (window.gc) {
            window.gc();
        }
    }

    // Task scheduling utilities
    scheduleIdleTask(callback, timeout = 1000) {
        if ('requestIdleCallback' in window) {
            requestIdleCallback(callback, { timeout });
        } else {
            setTimeout(callback, timeout);
        }
    }

    schedulePriorityTask(callback, priority = 'normal') {
        if ('scheduler' in window && window.scheduler.yield) {
            // Use scheduler API if available
            scheduler.postTask(callback, { priority });
        } else {
            // Fallback based on priority
            const delay = priority === 'high' ? 0 : 
                         priority === 'low' ? 100 : 10;
            setTimeout(callback, delay);
        }
    }
}

new MainThreadOptimizer();
```

## Cumulative Layout Shift (CLS)

### What is CLS?
CLS measures the sum total of all individual layout shift scores for every unexpected layout shift that occurs during the entire lifespan of the page.

### Measuring CLS

#### Using Performance Observer
```javascript
// CLS Tracking and Analysis
class CLSTracker {
    constructor() {
        this.clsValue = 0;
        this.layoutShifts = [];
        this.sessionValue = 0;
        this.lastLayoutShift = null;
        this.init();
    }

    init() {
        this.trackLayoutShifts();
        this.trackCumulativeShift();
        this.setupLayoutShiftPrevention();
    }

    trackLayoutShifts() {
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            
            entries.forEach(entry => {
                // Only count layout shifts without user interaction
                if (!entry.hadRecentInput) {
                    this.layoutShifts.push(entry);
                    this.sessionValue += entry.value;
                    
                    console.log('Layout Shift:', {
                        value: entry.value,
                        sessionValue: this.sessionValue,
                        element: entry.sources[0]?.node,
                        reason: this.getShiftReason(entry)
                    });
                    
                    this.analyzeShiftCause(entry);
                }
            });
        });

        observer.observe({
            type: 'layout-shift',
            buffered: true
        });
    }

    trackCumulativeShift() {
        // Calculate cumulative CLS
        let cumulativeShift = 0;
        
        const calculateCLS = () => {
            this.layoutShifts.forEach(shift => {
                if (!shift.hadRecentInput) {
                    cumulativeShift += shift.value;
                }
            });
            
            this.clsValue = cumulativeShift;
            console.log('Current CLS:', this.clsValue);
            
            this.sendToAnalytics('CLS', this.clsValue);
        };

        // Recalculate on various events
        ['load', 'DOMContentLoaded', 'resize', 'orientationchange'].forEach(event => {
            window.addEventListener(event, calculateCLS);
        });
    }

    getShiftReason(entry) {
        if (entry.sources && entry.sources.length > 0) {
            const source = entry.sources[0];
            return {
                node: source.node,
                previousRect: source.previousRect,
                currentRect: source.currentRect
            };
        }
        return 'Unknown';
    }

    analyzeShiftCause(entry) {
        if (entry.sources && entry.sources.length > 0) {
            entry.sources.forEach(source => {
                const node = source.node;
                
                if (node) {
                    this.identifyProblematicElement(node);
                }
            });
        }
    }

    identifyProblematicElement(element) {
        const tagName = element.tagName.toLowerCase();
        const issues = [];

        // Check common CLS culprits
        if (tagName === 'img' && !element.hasAttribute('width')) {
            issues.push('Image without dimensions');
        }
        
        if (tagName === 'iframe' && !element.hasAttribute('width')) {
            issues.push('Iframe without dimensions');
        }
        
        if (element.classList.contains('ad') || element.id.includes('ad')) {
            issues.push('Advertisement element');
        }

        if (issues.length > 0) {
            console.warn('CLS culprit detected:', {
                element: element,
                issues: issues,
                selector: this.getSelector(element)
            });
        }
    }

    getSelector(element) {
        if (element.id) {
            return `#${element.id}`;
        }
        
        if (element.className) {
            return `.${element.className.split(' ')[0]}`;
        }
        
        return element.tagName.toLowerCase();
    }

    setupLayoutShiftPrevention() {
        this.preventImageShifts();
        this.preventAdShifts();
        this.preventFontShifts();
        this.preventDynamicContentShifts();
    }

    preventImageShifts() {
        // Ensure all images have dimensions
        document.addEventListener('DOMContentLoaded', () => {
            document.querySelectorAll('img').forEach(img => {
                if (!img.hasAttribute('width') || !img.hasAttribute('height')) {
                    this.setImageDimensions(img);
                }
            });
        });
    }

    setImageDimensions(img) {
        const naturalWidth = img.naturalWidth;
        const naturalHeight = img.naturalHeight;
        
        if (naturalWidth && naturalHeight) {
            img.setAttribute('width', naturalWidth);
            img.setAttribute('height', naturalHeight);
            img.style.aspectRatio = `${naturalWidth} / ${naturalHeight}`;
        }
    }

    preventAdShifts() {
        // Reserve space for ads
        const adContainers = document.querySelectorAll('.ad-container, [id*="ad"]');
        
        adContainers.forEach(container => {
            container.style.minHeight = '250px';
            container.style.backgroundColor = '#f5f5f5';
        });
    }

    preventFontShifts() {
        // Use font-display: optional or swap
        const fontLink = document.createElement('link');
        fontLink.rel = 'preload';
        fontLink.as = 'font';
        fontLink.type = 'font/woff2';
        fontLink.crossOrigin = 'anonymous';
        document.head.appendChild(fontLink);
    }

    preventDynamicContentShifts() {
        // Reserve space for dynamic content
        const dynamicContainers = document.querySelectorAll('[data-dynamic-content]');
        
        dynamicContainers.forEach(container => {
            const expectedHeight = container.dataset.expectedHeight || '200px';
            container.style.minHeight = expectedHeight;
        });
    }

    sendToAnalytics(metric, value) {
        const data = {
            metric: metric,
            value: value,
            url: window.location.href,
            timestamp: Date.now(),
            shifts: this.layoutShifts.length
        };

        navigator.sendBeacon('/api/cls-analytics', JSON.stringify(data));
    }
}

new CLSTracker();
```

### CLS Optimization Strategies

#### 1. Reserve Space for Dynamic Content
```javascript
// Layout stability manager
class LayoutStabilityManager {
    constructor() {
        this.reservedSpaces = new Map();
        this.init();
    }

    init() {
        this.setupReservedSpaces();
        this.optimizeImages();
        this.handleDynamicContent();
        this.monitorDOMChanges();
    }

    setupReservedSpaces() {
        // Reserve space for common dynamic elements
        this.reserveAdSpaces();
        this.reserveEmbedSpaces();
        this.reserveLazyLoadSpaces();
    }

    reserveAdSpaces() {
        const adSelectors = [
            '.ad-banner',
            '.ad-container',
            '[id*="ad"]',
            '[class*="ad"]'
        ];

        adSelectors.forEach(selector => {
            document.querySelectorAll(selector).forEach(ad => {
                this.reserveSpace(ad, '250px', '90px');
            });
        });
    }

    reserveEmbedSpaces() {
        const embedSelectors = [
            'iframe',
            'embed',
            'object'
        ];

        embedSelectors.forEach(selector => {
            document.querySelectorAll(selector).forEach(embed => {
                if (!embed.hasAttribute('width') || !embed.hasAttribute('height')) {
                    this.reserveSpace(embed, '100%', '300px');
                }
            });
        });
    }

    reserveLazyLoadSpaces() {
        document.querySelectorAll('[data-lazy]').forEach(element => {
            const width = element.dataset.width || '100%';
            const height = element.dataset.height || '200px';
            this.reserveSpace(element, width, height);
        });
    }

    reserveSpace(element, width, height) {
        const reservedId = 'reserved-' + Math.random().toString(36).substr(2, 9);
        
        element.style.width = width;
        element.style.height = height;
        element.style.minHeight = height;
        element.dataset.reservedId = reservedId;
        
        this.reservedSpaces.set(reservedId, {
            element: element,
            originalDisplay: element.style.display
        });

        // Show loading state
        element.classList.add('reserved-space');
    }

    optimizeImages() {
        // Ensure all images have dimensions and aspect ratios
        document.querySelectorAll('img').forEach(img => {
            this.optimizeImageLayout(img);
        });

        // Handle responsive images
        this.optimizeResponsiveImages();
    }

    optimizeImageLayout(img) {
        if (!img.hasAttribute('width') || !img.hasAttribute('height')) {
            const naturalWidth = img.naturalWidth;
            const naturalHeight = img.naturalHeight;
            
            if (naturalWidth && naturalHeight) {
                img.setAttribute('width', naturalWidth);
                img.setAttribute('height', naturalHeight);
                
                // Set aspect ratio
                const aspectRatio = (naturalHeight / naturalWidth) * 100;
                img.style.aspectRatio = `${naturalWidth} / ${naturalHeight}`;
                
                // Add CSS for aspect ratio box
                img.classList.add('aspect-ratio-box');
            }
        }

        // Add loading state
        if (!img.complete) {
            img.classList.add('image-loading');
            img.addEventListener('load', () => {
                img.classList.remove('image-loading');
                img.classList.add('image-loaded');
            });
        }
    }

    optimizeResponsiveImages() {
        const responsiveImages = document.querySelectorAll('img[srcset]');
        
        responsiveImages.forEach(img => {
            // Calculate aspect ratio from srcset
            const sizes = img.getAttribute('sizes');
            const srcset = img.getAttribute('srcset');
            
            if (sizes && srcset) {
                this.calculateResponsiveDimensions(img, sizes, srcset);
            }
        });
    }

    handleDynamicContent() {
        // Observe dynamic content changes
        const observer = new MutationObserver((mutations) => {
            mutations.forEach(mutation => {
                mutation.addedNodes.forEach(node => {
                    if (node.nodeType === Node.ELEMENT_NODE) {
                        this.handleNewElement(node);
                    }
                });
            });
        });

        observer.observe(document.body, {
            childList: true,
            subtree: true
        });
    }

    handleNewElement(element) {
        // Handle different types of dynamic content
        if (element.tagName === 'IMG') {
            this.optimizeImageLayout(element);
        }
        
        if (element.tagName === 'IFRAME') {
            this.reserveSpace(element, '100%', '300px');
        }
        
        if (element.classList.contains('ad')) {
            this.reserveSpace(element, '100%', '250px');
        }

        // Check for content that might cause shifts
        this.checkForPotentialShifts(element);
    }

    checkForPotentialShifts(element) {
        const styles = window.getComputedStyle(element);
        
        // Check if element might cause layout shift
        if (styles.position === 'absolute' || styles.position === 'fixed') {
            return; // These don't affect layout
        }

        if (!element.offsetHeight || !element.offsetWidth) {
            console.warn('Element without dimensions added:', element);
        }
    }

    monitorDOMChanges() {
        // Monitor for layout-affecting attribute changes
        const attributeObserver = new MutationObserver((mutations) => {
            mutations.forEach(mutation => {
                if (mutation.type === 'attributes') {
                    const attributeName = mutation.attributeName;
                    
                    if (['src', 'srcset', 'width', 'height'].includes(attributeName)) {
                        this.handleAttributeChange(mutation.target, attributeName);
                    }
                }
            });
        });

        attributeObserver.observe(document.body, {
            attributes: true,
            attributeFilter: ['src', 'srcset', 'width', 'height', 'style'],
            subtree: true
        });
    }

    handleAttributeChange(element, attributeName) {
        if (attributeName === 'src' && element.tagName === 'IMG') {
            // Image source changed - ensure dimensions are maintained
            this.optimizeImageLayout(element);
        }
    }
}

// CSS for layout stability
const layoutStabilityCSS = `
.reserved-space {
    background: #f5f5f5;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #666;
    font-size: 14px;
}

.reserved-space::before {
    content: 'Loading...';
}

.image-loading {
    background: #f5f5f5;
    opacity: 0.7;
}

.image-loaded {
    opacity: 1;
    transition: opacity 0.3s ease;
}

.aspect-ratio-box {
    position: relative;
    height: 0;
    overflow: hidden;
}

.aspect-ratio-box img {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}

/* Prevent layout shifts during font loading */
.font-loading {
    visibility: hidden;
}

.font-loaded {
    visibility: visible;
}
`;

// Inject CSS
const style = document.createElement('style');
style.textContent = layoutStabilityCSS;
document.head.appendChild(style);

new LayoutStabilityManager();
```

## Performance Measurement Tools

### Comprehensive Performance Dashboard
```javascript
// Performance monitoring dashboard
class PerformanceDashboard {
    constructor() {
        this.metrics = {};
        this.thresholds = {
            LCP: { good: 2500, poor: 4000 },
            FID: { good: 100, poor: 300 },
            CLS: { good: 0.1, poor: 0.25 },
            INP: { good: 200, poor: 500 },
            TBT: { good: 200, poor: 600 }
        };
        this.init();
    }

    init() {
        this.setupWebVitals();
        this.setupCustomMetrics();
        this.setupRealUserMonitoring();
        this.createDashboard();
    }

    setupWebVitals() {
        // Core Web Vitals
        this.trackLCP();
        this.trackFID();
        this.trackCLS();
        this.trackINP();
        
        // Additional metrics
        this.trackFCP();
        this.trackTTI();
        this.trackTBT();
    }

    trackLCP() {
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            const lastEntry = entries[entries.length - 1];
            this.metrics.LCP = lastEntry.renderTime || lastEntry.loadTime;
            this.updateDashboard();
        });
        observer.observe({ entryTypes: ['largest-contentful-paint'] });
    }

    trackFID() {
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => {
                this.metrics.FID = entry.processingStart - entry.startTime;
                this.updateDashboard();
            });
        });
        observer.observe({ type: 'first-input', buffered: true });
    }

    trackCLS() {
        let clsValue = 0;
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => {
                if (!entry.hadRecentInput) {
                    clsValue += entry.value;
                }
            });
            this.metrics.CLS = clsValue;
            this.updateDashboard();
        });
        observer.observe({ type: 'layout-shift', buffered: true });
    }

    trackINP() {
        const interactionEntries = [];
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => interactionEntries.push(entry));
            
            // Calculate INP (98th percentile)
            if (interactionEntries.length > 0) {
                const sorted = interactionEntries.map(e => e.duration).sort((a, b) => a - b);
                const index = Math.floor(sorted.length * 0.98);
                this.metrics.INP = sorted[index];
                this.updateDashboard();
            }
        });
        observer.observe({ type: 'event', buffered: true, durationThreshold: 0 });
    }

    trackFCP() {
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            this.metrics.FCP = entries[0].startTime;
            this.updateDashboard();
        });
        observer.observe({ entryTypes: ['paint'] });
    }

    trackTBT() {
        let blockingTime = 0;
        const observer = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => {
                // Tasks over 50ms contribute to TBT
                const taskBlockingTime = entry.duration - 50;
                if (taskBlockingTime > 0) {
                    blockingTime += taskBlockingTime;
                }
            });
            this.metrics.TBT = blockingTime;
            this.updateDashboard();
        });
        observer.observe({ entryTypes: ['longtask'] });
    }

    setupCustomMetrics() {
        this.trackMemoryUsage();
        this.trackNetworkInfo();
        this.trackDOMSize();
        this.trackThirdPartyImpact();
    }

    trackMemoryUsage() {
        if ('memory' in performance) {
            setInterval(() => {
                this.metrics.memory = performance.memory;
                this.updateDashboard();
            }, 5000);
        }
    }

    trackNetworkInfo() {
        if ('connection' in navigator) {
            const connection = navigator.connection;
            this.metrics.network = {
                effectiveType: connection.effectiveType,
                downlink: connection.downlink,
                rtt: connection.rtt
            };
        }
    }

    trackDOMSize() {
        const observer = new MutationObserver(() => {
            this.metrics.DOMSize = {
                elements: document.getElementsByTagName('*').length,
                nodes: document.querySelectorAll('*').length
            };
        });
        observer.observe(document, { childList: true, subtree: true });
    }

    trackThirdPartyImpact() {
        const resources = performance.getEntriesByType('resource');
        const thirdParty = resources.filter(resource => {
            return !resource.name.includes(window.location.hostname);
        });
        
        this.metrics.thirdParty = {
            count: thirdParty.length,
            totalSize: thirdParty.reduce((sum, res) => sum + (res.transferSize || 0), 0),
            totalTime: thirdParty.reduce((sum, res) => sum + res.duration, 0)
        };
    }

    setupRealUserMonitoring() {
        // Collect RUM data
        this.collectNavigationTiming();
        this.collectResourceTiming();
        this.collectUserTiming();
    }

    collectNavigationTiming() {
        const navigation = performance.getEntriesByType('navigation')[0];
        if (navigation) {
            this.metrics.navigation = {
                DNS: navigation.domainLookupEnd - navigation.domainLookupStart,
                TCP: navigation.connectEnd - navigation.connectStart,
                SSL: navigation.connectEnd - navigation.secureConnectionStart,
                TTFB: navigation.responseStart - navigation.requestStart,
                download: navigation.responseEnd - navigation.responseStart,
                DOMContentLoaded: navigation.domContentLoadedEventEnd - navigation.navigationStart,
                load: navigation.loadEventEnd - navigation.navigationStart
            };
        }
    }

    collectResourceTiming() {
        const resources = performance.getEntriesByType('resource');
        this.metrics.resources = resources.map(resource => ({
            name: resource.name,
            duration: resource.duration,
            size: resource.transferSize,
            type: this.getResourceType(resource.name)
        }));
    }

    getResourceType(url) {
        if (url.includes('.css')) return 'CSS';
        if (url.includes('.js')) return 'JavaScript';
        if (url.match(/\.(jpg|jpeg|png|webp|avif|gif|svg)$/)) return 'Image';
        if (url.includes('.woff') || url.includes('.ttf')) return 'Font';
        return 'Other';
    }

    createDashboard() {
        const dashboard = document.createElement('div');
        dashboard.id = 'performance-dashboard';
        dashboard.style.cssText = `
            position: fixed;
            top: 10px;
            right: 10px;
            background: white;
            border: 2px solid #333;
            border-radius: 8px;
            padding: 15px;
            max-width: 400px;
            max-height: 600px;
            overflow-y: auto;
            z-index: 10000;
            font-family: Arial, sans-serif;
            font-size: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        `;

        document.body.appendChild(dashboard);
        this.dashboardElement = dashboard;
        this.updateDashboard();
    }

    updateDashboard() {
        if (!this.dashboardElement) return;

        let html = `
            <h3 style="margin: 0 0 15px 0; color: #333;">Performance Dashboard</h3>
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
        `;

        // Core Web Vitals
        html += this.createMetricCard('LCP', this.metrics.LCP, 'ms');
        html += this.createMetricCard('FID', this.metrics.FID, 'ms');
        html += this.createMetricCard('CLS', this.metrics.CLS, '');
        html += this.createMetricCard('INP', this.metrics.INP, 'ms');
        html += this.createMetricCard('FCP', this.metrics.FCP, 'ms');
        html += this.createMetricCard('TBT', this.metrics.TBT, 'ms');

        html += `</div>`;

        // Additional metrics
        if (this.metrics.navigation) {
            html += `<div style="margin-top: 15px; border-top: 1px solid #ddd; padding-top: 10px;">`;
            html += `<h4 style="margin: 10px 0 5px 0;">Navigation Timing</h4>`;
            
            Object.entries(this.metrics.navigation).forEach(([key, value]) => {
                html += `<div style="display: flex; justify-content: space-between; margin: 2px 0;">
                    <span>${key}:</span>
                    <span>${Math.round(value)}ms</span>
                </div>`;
            });
            
            html += `</div>`;
        }

        this.dashboardElement.innerHTML = html;
    }

    createMetricCard(name, value, unit) {
        if (value === undefined) return '';

        const threshold = this.thresholds[name];
        let status = 'unknown';
        let color = '#666';

        if (threshold) {
            if (value <= threshold.good) {
                status = 'good';
                color = '#4CAF50';
            } else if (value <= threshold.poor) {
                status = 'needs-improvement';
                color = '#FF9800';
            } else {
                status = 'poor';
                color = '#F44336';
            }
        }

        return `
            <div style="border: 1px solid #ddd; border-radius: 4px; padding: 8px; background: ${color}10;">
                <div style="font-weight: bold; color: ${color};">${name}</div>
                <div style="font-size: 14px; font-weight: bold;">${Math.round(value)}${unit}</div>
                <div style="font-size: 10px; color: ${color};">${status}</div>
            </div>
        `;
    }

    // Export data for analysis
    exportData() {
        return {
            timestamp: Date.now(),
            url: window.location.href,
            userAgent: navigator.userAgent,
            metrics: this.metrics
        };
    }
}

// Initialize dashboard (only in development)
if (process.env.NODE_ENV === 'development') {
    const dashboard = new PerformanceDashboard();
    
    // Export global for debugging
    window.performanceDashboard = dashboard;
}
```

## Optimization Strategies

### Comprehensive Optimization Framework
```javascript
// Complete performance optimization framework
class PerformanceOptimizer {
    constructor() {
        this.optimizations = new Map();
        this.init();
    }

    init() {
        this.applyCriticalOptimizations();
        this.setupLazyLoading();
        this.optimizeResources();
        this.setupCaching();
        this.monitorPerformance();
    }

    applyCriticalOptimizations() {
        // 1. Critical CSS inlining
        this.inlineCriticalCSS();
        
        // 2. Font optimization
        this.optimizeFonts();
        
        // 3. Image optimization
        this.optimizeImages();
        
        // 4. JavaScript optimization
        this.optimizeJavaScript();
    }

    inlineCriticalCSS() {
        // Extract and inline critical CSS
        const criticalSelectors = [
            '.header', '.navigation', '.hero', '.main-content',
            '.above-fold', '.critical-component'
        ];

        let criticalCSS = '';
        
        criticalSelectors.forEach(selector => {
            const elements = document.querySelectorAll(selector);
            elements.forEach(element => {
                const styles = window.getComputedStyle(element);
                // Extract critical styles (simplified)
                criticalCSS += `${selector} { `;
                criticalCSS += `display: ${styles.display}; `;
                criticalCSS += `position: ${styles.position}; `;
                criticalCSS += `width: ${styles.width}; `;
                criticalCSS += `height: ${styles.height}; `;
                criticalCSS += `} `;
            });
        });

        // Create style element for critical CSS
        const style = document.createElement('style');
        style.textContent = criticalCSS;
        document.head.appendChild(style);

        // Load non-critical CSS asynchronously
        this.loadNonCriticalCSS();
    }

    loadNonCriticalCSS() {
        const link = document.createElement('link');
        link.rel = 'stylesheet';
        link.href = '/css/non-critical.css';
        link.media = 'print';
        link.onload = () => {
            link.media = 'all';
        };
        document.head.appendChild(link);
    }

    optimizeFonts() {
        // Preload critical fonts
        const criticalFonts = [
            '/fonts/primary.woff2',
            '/fonts/heading.woff2'
        ];

        criticalFonts.forEach(fontUrl => {
            const link = document.createElement('link');
            link.rel = 'preload';
            link.href = fontUrl;
            link.as = 'font';
            link.type = 'font/woff2';
            link.crossOrigin = 'anonymous';
            document.head.appendChild(link);
        });

        // Use font-display: swap
        const fontFaceCSS = `
            @font-face {
                font-family: 'PrimaryFont';
                src: url('/fonts/primary.woff2') format('woff2');
                font-display: swap;
            }
        `;

        const style = document.createElement('style');
        style.textContent = fontFaceCSS;
        document.head.appendChild(style);
    }

    optimizeImages() {
        const images = document.querySelectorAll('img');
        
        images.forEach(img => {
            // Lazy load non-critical images
            if (!this.isAboveTheFold(img)) {
                img.loading = 'lazy';
                img.decoding = 'async';
            }

            // Optimize image format
            this.convertToModernFormat(img);
            
            // Set dimensions
            this.ensureImageDimensions(img);
        });
    }

    isAboveTheFold(element) {
        const rect = element.getBoundingClientRect();
        return rect.top < window.innerHeight;
    }

    convertToModernFormat(img) {
        const src = img.getAttribute('src');
        if (!src) return;

        // Convert to WebP if supported
        if (this.supportsWebP() && src.match(/\.(jpg|jpeg|png)$/)) {
            const webpSrc = src.replace(/\.(jpg|jpeg|png)$/, '.webp');
            img.setAttribute('src', webpSrc);
        }
    }

    supportsWebP() {
        const canvas = document.createElement('canvas');
        return canvas.toDataURL('image/webp').indexOf('data:image/webp') === 0;
    }

    ensureImageDimensions(img) {
        if (!img.hasAttribute('width') || !img.hasAttribute('height')) {
            const naturalWidth = img.naturalWidth;
            const naturalHeight = img.naturalHeight;
            
            if (naturalWidth && naturalHeight) {
                img.setAttribute('width', naturalWidth);
                img.setAttribute('height', naturalHeight);
                img.style.aspectRatio = `${naturalWidth} / ${naturalHeight}`;
            }
        }
    }

    optimizeJavaScript() {
        // Defer non-critical JavaScript
        this.deferNonCriticalScripts();
        
        // Optimize event handlers
        this.optimizeEventHandling();
        
        // Use web workers for heavy tasks
        this.setupWebWorkers();
    }

    deferNonCriticalScripts() {
        const scripts = document.querySelectorAll('script[src]');
        
        scripts.forEach(script => {
            if (!script.hasAttribute('async') && 
                !script.hasAttribute('defer') &&
                !this.isCriticalScript(script.src)) {
                script.defer = true;
            }
        });
    }

    isCriticalScript(src) {
        const criticalScripts = [
            'critical.js',
            'framework.js',
            'polyfills.js'
        ];
        
        return criticalScripts.some(critical => src.includes(critical));
    }

    optimizeEventHandling() {
        // Use passive event listeners for scroll/touch
        this.addPassiveEventListeners();
        
        // Debounce and throttle expensive handlers
        this.optimizeExpensiveHandlers();
    }

    addPassiveEventListeners() {
        const events = ['touchstart', 'touchmove', 'wheel', 'mousewheel'];
        
        events.forEach(event => {
            document.addEventListener(event, () => {}, {
                passive: true,
                capture: false
            });
        });
    }

    optimizeExpensiveHandlers() {
        // Optimize scroll handlers
        this.optimizeScrollHandlers();
        
        // Optimize resize handlers
        this.optimizeResizeHandlers();
        
        // Optimize input handlers
        this.optimizeInputHandlers();
    }

    setupLazyLoading() {
        this.lazyLoadImages();
        this.lazyLoadComponents();
        this.lazyLoadThirdParty();
    }

    lazyLoadImages() {
        const imageObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const img = entry.target;
                    img.src = img.dataset.src;
                    img.classList.remove('lazy');
                    observer.unobserve(img);
                }
            });
        });

        document.querySelectorAll('img[data-src]').forEach(img => {
            imageObserver.observe(img);
        });
    }

    lazyLoadComponents() {
        const componentObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const component = entry.target;
                    this.loadComponent(component);
                    observer.unobserve(component);
                }
            });
        });

        document.querySelectorAll('[data-component]').forEach(component => {
            componentObserver.observe(component);
        });
    }

    lazyLoadThirdParty() {
        // Lazy load analytics, ads, social widgets
        const thirdPartyConfig = [
            {
                selector: '[data-analytics]',
                loadCondition: () => true,
                loader: this.loadAnalytics.bind(this)
            },
            {
                selector: '[data-social-widget]',
                loadCondition: () => this.isNearViewport('[data-social-widget]'),
                loader: this.loadSocialWidgets.bind(this)
            }
        ];

        thirdPartyConfig.forEach(config => {
            if (config.loadCondition()) {
                config.loader();
            }
        });
    }

    optimizeResources() {
        this.compressTextResources();
        this.optimizeCaching();
        this.prioritizeResources();
    }

    compressTextResources() {
        // Apply Brotli/Gzip compression (handled server-side)
        // Set appropriate content encoding headers
    }

    optimizeCaching() {
        // Service Worker caching strategies
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('/sw.js');
        }

        // HTTP caching headers
        this.setCachingHeaders();
    }

    setCachingHeaders() {
        // This would typically be set server-side
        // Example headers for different resource types
        const cacheConfig = {
            '*.html': 'max-age=300',
            '*.css': 'max-age=31536000',
            '*.js': 'max-age=31536000',
            '*.woff2': 'max-age=31536000',
            '*.webp': 'max-age=31536000'
        };
    }

    prioritizeResources() {
        // Use Resource Hints
        this.addResourceHints();
        
        // Preload critical resources
        this.preloadCriticalResources();
    }

    addResourceHints() {
        const hints = [
            { rel: 'dns-prefetch', href: 'https://fonts.googleapis.com' },
            { rel: 'preconnect', href: 'https://fonts.gstatic.com' },
            { rel: 'prerender', href: '/next-page' }
        ];

        hints.forEach(hint => {
            const link = document.createElement('link');
            link.rel = hint.rel;
            link.href = hint.href;
            document.head.appendChild(link);
        });
    }

    preloadCriticalResources() {
        const criticalResources = [
            '/css/critical.css',
            '/fonts/primary.woff2',
            '/images/hero-image.webp'
        ];

        criticalResources.forEach(resource => {
            const link = document.createElement('link');
            link.rel = 'preload';
            link.href = resource;
            link.as = this.getResourceType(resource);
            document.head.appendChild(link);
        });
    }

    setupCaching() {
        // Service Worker caching
        this.setupServiceWorker();
        
        // Memory caching for frequently used data
        this.setupMemoryCache();
    }

    setupServiceWorker() {
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('/sw.js', {
                scope: '/'
            }).then(registration => {
                console.log('Service Worker registered:', registration);
            });
        }
    }

    setupMemoryCache() {
        this.cache = new Map();
        
        // Cache API responses
        this.cacheAPIResponses();
        
        // Cache DOM queries
        this.cacheDOMQueries();
    }

    monitorPerformance() {
        // Real User Monitoring
        this.setupRUM();
        
        // Synthetic monitoring
        this.setupSyntheticMonitoring();
        
        // Business metrics correlation
        this.correlateWithBusinessMetrics();
    }

    setupRUM() {
        // Collect real user metrics
        this.collectWebVitals();
        this.collectCustomMetrics();
        this.trackUserJourney();
    }

    collectWebVitals() {
        // Use web-vitals library or custom implementation
        this.trackLCP();
        this.trackFID();
        this.trackCLS();
    }

    collectCustomMetrics() {
        // Custom business-specific metrics
        this.trackTimeToFirstComponent();
        this.trackHeroElementReady();
        this.trackCriticalActionComplete();
    }

    trackUserJourney() {
        // Track user interactions and conversions
        this.trackUserInteractions();
        this.trackConversionEvents();
        this.trackUserSatisfaction();
    }

    // Utility methods
    getResourceType(url) {
        if (url.endsWith('.css')) return 'style';
        if (url.endsWith('.js')) return 'script';
        if (url.endsWith('.woff2')) return 'font';
        if (url.match(/\.(webp|avif|jpg|jpeg|png|gif)$/)) return 'image';
        return 'fetch';
    }

    isNearViewport(selector) {
        const element = document.querySelector(selector);
        if (!element) return false;
        
        const rect = element.getBoundingClientRect();
        return rect.top < window.innerHeight * 2;
    }

    // Performance budgeting
    setupPerformanceBudget() {
        this.budget = {
            LCP: 2500,
            FID: 100,
            CLS: 0.1,
            size: {
                HTML: 100 * 1024, // 100KB
                CSS: 50 * 1024,   // 50KB
                JS: 200 * 1024,   // 200KB
                Images: 500 * 1024 // 500KB
            }
        };

        this.monitorBudgetCompliance();
    }

    monitorBudgetCompliance() {
        setInterval(() => {
            this.checkSizeBudget();
            this.checkMetricBudget();
        }, 5000);
    }

    checkSizeBudget() {
        const resources = performance.getEntriesByType('resource');
        
        resources.forEach(resource => {
            const type = this.getResourceType(resource.name);
            const size = resource.transferSize || 0;
            
            if (size > this.budget.size[type]) {
                console.warn(`Budget exceeded for ${type}: ${size} bytes`);
            }
        });
    }

    checkMetricBudget() {
        Object.entries(this.budget).forEach(([metric, threshold]) => {
            if (typeof threshold === 'number' && this.metrics[metric] > threshold) {
                console.warn(`Budget exceeded for ${metric}: ${this.metrics[metric]}`);
            }
        });
    }
}

// Initialize optimizer
const optimizer = new PerformanceOptimizer();
```

## Advanced Performance Techniques

### Advanced Optimization Strategies
```javascript
// Advanced performance optimization techniques
class AdvancedPerformanceOptimizer {
    constructor() {
        this.advancedFeatures = new Map();
        this.init();
    }

    init() {
        this.setupPreloading();
        this.optimizeRendering();
        this.implementPRPLPattern();
        this.useModernAPIs();
        this.setupPredictiveLoading();
    }

    setupPreloading() {
        // Predictive preloading based on user behavior
        this.predictivePreload();
        
        // Prefetch next likely pages
        this.prefetchNextPages();
        
        // Preload critical API data
        this.preloadAPIData();
    }

    predictivePreload() {
        // Preload resources based on mouse movement
        document.addEventListener('mousemove', this.debounce((e) => {
            const hoveredElement = document.elementFromPoint(e.clientX, e.clientY);
            if (hoveredElement) {
                this.preloadBasedOnHover(hoveredElement);
            }
        }, 100));

        // Preload based on scroll direction
        let lastScrollY = window.scrollY;
        window.addEventListener('scroll', this.debounce(() => {
            const currentScrollY = window.scrollY;
            const direction = currentScrollY > lastScrollY ? 'down' : 'up';
            this.preloadBasedOnScroll(direction);
            lastScrollY = currentScrollY;
        }, 50));
    }

    preloadBasedOnHover(element) {
        const link = element.closest('a');
        if (link && link.href) {
            // Prefetch the linked page
            const prefetchLink = document.createElement('link');
            prefetchLink.rel = 'prefetch';
            prefetchLink.href = link.href;
            document.head.appendChild(prefetchLink);
        }

        // Preload images in hovered section
        const images = element.querySelectorAll('img[data-src]');
        images.forEach(img => {
            if (this.isNearViewport(img)) {
                img.src = img.dataset.src;
            }
        });
    }

    preloadBasedOnScroll(direction) {
        const viewportHeight = window.innerHeight;
        const preloadDistance = viewportHeight * 2; // Preload 2 viewports ahead

        if (direction === 'down') {
            this.preloadContentBelow(preloadDistance);
        } else {
            this.preloadContentAbove(preloadDistance);
        }
    }

    preloadContentBelow(distance) {
        const fromY = window.scrollY + window.innerHeight;
        const toY = fromY + distance;
        
        this.preloadInRange(fromY, toY);
    }

    preloadContentAbove(distance) {
        const fromY = Math.max(0, window.scrollY - distance);
        const toY = window.scrollY;
        
        this.preloadInRange(fromY, toY);
    }

    preloadInRange(fromY, toY) {
        const elements = document.elementsFromPoint(window.innerWidth / 2, fromY);
        elements.forEach(element => {
            // Preload resources in this range
            this.preloadElementResources(element);
        });
    }

    prefetchNextPages() {
        // Prefetch likely next pages based on analytics
        const likelyPages = this.getLikelyNextPages();
        
        likelyPages.forEach(page => {
            const link = document.createElement('link');
            link.rel = 'prefetch';
            link.href = page.url;
            link.as = 'document';
            document.head.appendChild(link);
        });
    }

    getLikelyNextPages() {
        // Based on user behavior analytics
        return [
            { url: '/products', probability: 0.8 },
            { url: '/about', probability: 0.6 },
            { url: '/contact', probability: 0.4 }
        ].filter(page => page.probability > 0.5);
    }

    optimizeRendering() {
        // Use will-change for known animations
        this.applyWillChange();
        
        // Promote elements to their own layers
        this.promoteToLayers();
        
        // Optimize compositing
        this.optimizeCompositing();
    }

    applyWillChange() {
        const animatedElements = document.querySelectorAll('.animate, [data-animate]');
        
        animatedElements.forEach(element => {
            element.style.willChange = 'transform, opacity';
            
            // Clean up will-change after animation
            element.addEventListener('animationend', () => {
                element.style.willChange = 'auto';
            });
        });
    }

    promoteToLayers() {
        // Promote fixed/sticky elements to their own layers
        const layeredElements = document.querySelectorAll(
            '.header, .sticky, .fixed, [data-sticky]'
        );
        
        layeredElements.forEach(element => {
            element.style.transform = 'translateZ(0)';
        });
    }

    implementPRPLPattern() {
        // Push critical resources
        this.pushCriticalResources();
        
        // Render initial route
        this.renderInitialRoute();
        
        // Pre-cache remaining routes
        this.precacheRoutes();
        
        // Lazy-load other routes
        this.lazyLoadRoutes();
    }

    pushCriticalResources() {
        // Use HTTP/2 Server Push (server-side)
        // This is typically configured on the server
        console.log('Critical resources should be pushed via HTTP/2');
    }

    renderInitialRoute() {
        // Ensure initial route is rendered quickly
        this.ensureCriticalCSSLoaded();
        this.ensureCriticalJSExecuted();
    }

    precacheRoutes() {
        // Pre-cache likely next routes
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.ready.then(registration => {
                registration.active.postMessage({
                    type: 'PRECACHE_ROUTES',
                    routes: this.getLikelyNextPages().map(page => page.url)
                });
            });
        }
    }

    lazyLoadRoutes() {
        // Lazy load route-specific resources
        document.addEventListener('click', (e) => {
            const link = e.target.closest('a');
            if (link && link.href && this.isInternalLink(link.href)) {
                this.preloadRoute(link.href);
            }
        });
    }

    useModernAPIs() {
        // Use modern browser APIs for better performance
        this.usePriorityHints();
        this.useContentVisibility();
        this.useLazyLoadingAPI();
        this.useStorageAPI();
    }

    usePriorityHints() {
        // Add fetchpriority to critical resources
        const criticalImages = document.querySelectorAll('.hero-image, .logo');
        criticalImages.forEach(img => {
            img.fetchPriority = 'high';
        });

        const nonCriticalImages = document.querySelectorAll('.lazy-image');
        nonCriticalImages.forEach(img => {
            img.fetchPriority = 'low';
        });
    }

    useContentVisibility() {
        // Use content-visibility for off-screen content
        const sections = document.querySelectorAll('section, .content-section');
        
        sections.forEach(section => {
            if (!this.isVisible(section)) {
                section.style.contentVisibility = 'auto';
                section.style.containIntrinsicSize = 'auto 500px';
            }
        });
    }

    useLazyLoadingAPI() {
        // Use native lazy loading
        const images = document.querySelectorAll('img[loading="lazy"]');
        const iframes = document.querySelectorAll('iframe[loading="lazy"]');
        
        // Browser will handle lazy loading automatically
    }

    useStorageAPI() {
        // Use Cache API for dynamic data
        this.setupDynamicCaching();
        
        // Use IndexedDB for large datasets
        this.setupIndexedDBCaching();
    }

    setupPredictiveLoading() {
        // Machine learning based predictive loading
        this.analyzeUserPatterns();
        this.predictUserIntent();
        this.preloadBasedOnPrediction();
    }

    analyzeUserPatterns() {
        // Analyze common user paths and behaviors
        const userBehavior = this.getUserBehavior();
        this.updatePredictionModel(userBehavior);
    }

    getUserBehavior() {
        // Get user behavior from analytics
        return {
            commonPaths: ['/home', '/products', '/product-detail'],
            averageTimeOnPage: 45000,
            commonActions: ['search', 'filter', 'add-to-cart']
        };
    }

    updatePredictionModel(behavior) {
        // Update ML model with new behavior data
        // This would typically send data to a backend service
        fetch('/api/user-behavior', {
            method: 'POST',
            body: JSON.stringify(behavior)
        });
    }

    predictUserIntent() {
        // Predict what user will do next
        const currentPath = window.location.pathname;
        const userActions = this.trackUserActions();
        
        return this.calculateNextIntent(currentPath, userActions);
    }

    preloadBasedOnPrediction() {
        const predictedIntent = this.predictUserIntent();
        
        switch (predictedIntent.action) {
            case 'view-product':
                this.preloadProductPage(predictedIntent.data);
                break;
            case 'search':
                this.preloadSearchResults(predictedIntent.data);
                break;
            case 'checkout':
                this.preloadCheckoutPage();
                break;
        }
    }

    // Utility methods
    debounce(func, wait) {
        let timeout;
        return function executedFunction(...args) {
            const later = () => {
                clearTimeout(timeout);
                func(...args);
            };
            clearTimeout(timeout);
            timeout = setTimeout(later, wait);
        };
    }

    isNearViewport(element) {
        const rect = element.getBoundingClientRect();
        const buffer = window.innerHeight * 0.5;
        return rect.top < window.innerHeight + buffer;
    }

    isVisible(element) {
        const rect = element.getBoundingClientRect();
        return (
            rect.top >= 0 &&
            rect.left >= 0 &&
            rect.bottom <= window.innerHeight &&
            rect.right <= window.innerWidth
        );
    }

    isInternalLink(href) {
        return href.startsWith(window.location.origin);
    }
}

// Initialize advanced optimizer
const advancedOptimizer = new AdvancedPerformanceOptimizer();
```

This comprehensive guide covers Core Web Vitals from basic measurement to advanced optimization techniques. Remember that performance optimization is an ongoing process that requires continuous monitoring and adjustment based on real user data and changing business requirements.