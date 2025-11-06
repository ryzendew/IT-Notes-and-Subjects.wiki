# Progressive Web Apps (PWA) Complete Guide: Offline Functionality

## Table of Contents
- [Introduction to PWAs](#introduction-to-pwas)
- [Service Workers](#service-workers)
- [Caching Strategies](#caching-strategies)
- [Offline Functionality](#offline-functionality)
- [Background Sync](#background-sync)
- [Push Notifications](#push-notifications)
- [App Manifest](#app-manifest)
- [Advanced PWA Features](#advanced-pwa-features)
- [Testing & Debugging](#testing--debugging)
- [Best Practices](#best-practices)

## Introduction to PWAs

### What are Progressive Web Apps?
PWAs are web applications that use modern web capabilities to deliver an app-like experience to users.

### Key PWA Characteristics
- **Reliable**: Load instantly and never show the downasaur
- **Fast**: Respond quickly to user interactions
- **Engaging**: Feel like a natural app on the device

### Core Technologies
1. **Service Workers**: Background scripts for offline functionality
2. **Web App Manifest**: JSON file for app installation
3. **HTTPS**: Required for service workers
4. **App Shell**: Basic UI framework

### Basic PWA Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My PWA</title>
    <link rel="manifest" href="manifest.json">
    <link rel="icon" href="icons/icon-192x192.png">
    <style>
        /* App styles */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background: #f5f5f5;
        }
    </style>
</head>
<body>
    <div id="app">
        <h1>My Progressive Web App</h1>
        <p>This works offline!</p>
    </div>

    <script>
        // Register service worker
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('/sw.js')
                .then(registration => {
                    console.log('SW registered: ', registration);
                })
                .catch(registrationError => {
                    console.log('SW registration failed: ', registrationError);
                });
        }
    </script>
</body>
</html>
```

## Service Workers

### What are Service Workers?
Service workers are scripts that run in the background, separate from web pages, enabling features like offline support and push notifications.

### Service Worker Lifecycle
1. **Registration**: Register the service worker
2. **Install**: Cache resources during installation
3. **Activate**: Clean up old caches
4. **Fetch**: Intercept network requests

### Basic Service Worker Setup
```javascript
// sw.js - Basic Service Worker

const CACHE_NAME = 'my-pwa-cache-v1';
const urlsToCache = [
    '/',
    '/index.html',
    '/styles/main.css',
    '/scripts/app.js',
    '/images/logo.png'
];

// Install event - cache resources
self.addEventListener('install', event => {
    console.log('Service Worker: Installed');
    
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then(cache => {
                console.log('Service Worker: Caching files');
                return cache.addAll(urlsToCache);
            })
            .then(() => self.skipWaiting())
    );
});

// Activate event - clean up old caches
self.addEventListener('activate', event => {
    console.log('Service Worker: Activated');
    
    event.waitUntil(
        caches.keys().then(cacheNames => {
            return Promise.all(
                cacheNames.map(cache => {
                    if (cache !== CACHE_NAME) {
                        console.log('Service Worker: Clearing old cache');
                        return caches.delete(cache);
                    }
                })
            );
        }).then(() => self.clients.claim())
    );
});

// Fetch event - serve cached content when offline
self.addEventListener('fetch', event => {
    console.log('Service Worker: Fetching', event.request.url);
    
    event.respondWith(
        caches.match(event.request)
            .then(response => {
                // Return cached version or fetch from network
                return response || fetch(event.request);
            })
    );
});
```

### Advanced Service Worker with Error Handling
```javascript
// sw-advanced.js

const CACHE_NAME = 'my-pwa-cache-v2';
const API_CACHE_NAME = 'api-cache-v1';
const urlsToCache = [
    '/',
    '/index.html',
    '/styles/main.css',
    '/scripts/app.js',
    '/images/logo.png',
    '/offline.html'
];

// Enhanced install with error handling
self.addEventListener('install', event => {
    console.log('Service Worker: Installing...');
    
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then(cache => {
                console.log('Opened cache');
                return cache.addAll(urlsToCache)
                    .then(() => {
                        console.log('All resources cached successfully');
                    })
                    .catch(error => {
                        console.error('Failed to cache some resources:', error);
                    });
            })
            .then(() => self.skipWaiting())
    );
});

// Enhanced activate with version management
self.addEventListener('activate', event => {
    console.log('Service Worker: Activating...');
    
    event.waitUntil(
        caches.keys().then(cacheNames => {
            return Promise.all(
                cacheNames.map(cacheName => {
                    if (![CACHE_NAME, API_CACHE_NAME].includes(cacheName)) {
                        console.log('Deleting old cache:', cacheName);
                        return caches.delete(cacheName);
                    }
                })
            );
        }).then(() => {
            console.log('Service Worker: Ready to handle fetches!');
            return self.clients.claim();
        })
    );
});

// Enhanced fetch with different strategies
self.addEventListener('fetch', event => {
    const request = event.request;
    const url = new URL(request.url);
    
    // Skip non-GET requests
    if (request.method !== 'GET') {
        return;
    }
    
    // API requests strategy
    if (url.pathname.startsWith('/api/')) {
        event.respondWith(handleApiRequest(request));
        return;
    }
    
    // Static assets strategy
    if (request.destination === 'image') {
        event.respondWith(handleImageRequest(request));
        return;
    }
    
    // HTML pages strategy
    event.respondWith(handleHtmlRequest(request));
});

// Strategy for API requests: Network first, then cache
async function handleApiRequest(request) {
    const cache = await caches.open(API_CACHE_NAME);
    
    try {
        // Try network first
        const networkResponse = await fetch(request);
        
        // Cache the successful response
        if (networkResponse.status === 200) {
            cache.put(request, networkResponse.clone());
        }
        
        return networkResponse;
    } catch (error) {
        // Network failed, try cache
        const cachedResponse = await cache.match(request);
        if (cachedResponse) {
            return cachedResponse;
        }
        
        // Both network and cache failed
        return new Response(
            JSON.stringify({ error: 'You are offline and no cached data available' }),
            {
                status: 503,
                headers: { 'Content-Type': 'application/json' }
            }
        );
    }
}

// Strategy for images: Cache first, then network
async function handleImageRequest(request) {
    const cache = await caches.open(CACHE_NAME);
    const cachedResponse = await cache.match(request);
    
    if (cachedResponse) {
        return cachedResponse;
    }
    
    try {
        const networkResponse = await fetch(request);
        cache.put(request, networkResponse.clone());
        return networkResponse;
    } catch (error) {
        // Return a placeholder image if both cache and network fail
        return cache.match('/images/placeholder.png');
    }
}

// Strategy for HTML: Network first, then cache with offline page fallback
async function handleHtmlRequest(request) {
    try {
        // Try network first for fresh content
        const networkResponse = await fetch(request);
        
        // Cache the response for future use
        const cache = await caches.open(CACHE_NAME);
        cache.put(request, networkResponse.clone());
        
        return networkResponse;
    } catch (error) {
        // Network failed, try cache
        const cachedResponse = await caches.match(request);
        if (cachedResponse) {
            return cachedResponse;
        }
        
        // Both failed, show offline page
        return caches.match('/offline.html');
    }
}
```

## Caching Strategies

### Common Caching Strategies

#### 1. Cache First (Offline First)
```javascript
// Cache First Strategy
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request)
            .then(response => {
                // Return cached version
                if (response) {
                    return response;
                }
                
                // Otherwise get from network
                return fetch(event.request)
                    .then(response => {
                        // Cache the new response
                        return caches.open(CACHE_NAME)
                            .then(cache => {
                                cache.put(event.request, response.clone());
                                return response;
                            });
                    });
            })
    );
});
```

#### 2. Network First (Fresh Content)
```javascript
// Network First Strategy
self.addEventListener('fetch', event => {
    event.respondWith(
        fetch(event.request)
            .then(response => {
                // Cache the successful response
                return caches.open(CACHE_NAME)
                    .then(cache => {
                        cache.put(event.request, response.clone());
                        return response;
                    });
            })
            .catch(() => {
                // Network failed, try cache
                return caches.match(event.request);
            })
    );
});
```

#### 3. Stale-While-Revalidate
```javascript
// Stale-While-Revalidate Strategy
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request)
            .then(cachedResponse => {
                // Always make network request to update cache
                const fetchPromise = fetch(event.request)
                    .then(networkResponse => {
                        // Update cache with fresh response
                        return caches.open(CACHE_NAME)
                            .then(cache => {
                                cache.put(event.request, networkResponse.clone());
                                return networkResponse;
                            });
                    });
                
                // Return cached response immediately, then update
                return cachedResponse || fetchPromise;
            })
    );
});
```

#### 4. Cache with Network Fallback
```javascript
// Cache with Network Fallback
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request)
            .then(response => {
                if (response) {
                    // Return cached version and update cache in background
                    updateCache(event.request);
                    return response;
                }
                
                // Not in cache, get from network
                return fetch(event.request)
                    .then(response => {
                        // Cache the new response
                        return caches.open(CACHE_NAME)
                            .then(cache => {
                                cache.put(event.request, response.clone());
                                return response;
                            });
                    })
                    .catch(() => {
                        // Both cache and network failed
                        return offlineResponse(event.request);
                    });
            })
    );
});

function updateCache(request) {
    fetch(request)
        .then(response => {
            return caches.open(CACHE_NAME)
                .then(cache => {
                    cache.put(request, response);
                });
        })
        .catch(() => {
            // Silently fail update
        });
}

function offlineResponse(request) {
    // Return appropriate offline response based on request type
    if (request.destination === 'document') {
        return caches.match('/offline.html');
    }
    
    if (request.destination === 'image') {
        return caches.match('/images/offline-image.png');
    }
    
    return new Response('Offline', {
        status: 503,
        statusText: 'Service Unavailable'
    });
}
```

### Dynamic Caching
```javascript
// Dynamic caching based on request type
self.addEventListener('fetch', event => {
    const request = event.request;
    const url = new URL(request.url);
    
    // Different strategies for different content types
    if (url.pathname.endsWith('.html')) {
        event.respondWith(handleHtmlRequest(request));
    } else if (request.destination === 'image') {
        event.respondWith(handleImageRequest(request));
    } else if (url.pathname.startsWith('/api/')) {
        event.respondWith(handleApiRequest(request));
    } else {
        event.respondWith(handleOtherRequest(request));
    }
});

async function handleHtmlRequest(request) {
    // Network first for HTML
    try {
        const networkResponse = await fetch(request);
        const cache = await caches.open(CACHE_NAME);
        cache.put(request, networkResponse.clone());
        return networkResponse;
    } catch {
        const cachedResponse = await caches.match(request);
        return cachedResponse || caches.match('/offline.html');
    }
}

async function handleImageRequest(request) {
    // Cache first for images
    const cachedResponse = await caches.match(request);
    if (cachedResponse) {
        return cachedResponse;
    }
    
    try {
        const networkResponse = await fetch(request);
        const cache = await caches.open(CACHE_NAME);
        cache.put(request, networkResponse.clone());
        return networkResponse;
    } catch {
        return caches.match('/images/placeholder.png');
    }
}

async function handleApiRequest(request) {
    // Network first for API, with cache fallback
    try {
        const networkResponse = await fetch(request);
        
        if (networkResponse.status === 200) {
            const cache = await caches.open(API_CACHE_NAME);
            cache.put(request, networkResponse.clone());
        }
        
        return networkResponse;
    } catch {
        const cachedResponse = await caches.match(request);
        if (cachedResponse) {
            return cachedResponse;
        }
        
        return new Response(
            JSON.stringify({ error: 'Offline', cached: false }),
            { headers: { 'Content-Type': 'application/json' } }
        );
    }
}

async function handleOtherRequest(request) {
    // Generic cache-first strategy
    const cachedResponse = await caches.match(request);
    if (cachedResponse) {
        return cachedResponse;
    }
    
    try {
        const networkResponse = await fetch(request);
        const cache = await caches.open(CACHE_NAME);
        cache.put(request, networkResponse.clone());
        return networkResponse;
    } catch {
        return new Response('Offline', { status: 503 });
    }
}
```

## Offline Functionality

### Offline Detection
```javascript
// Online/Offline detection
class NetworkStatus {
    constructor() {
        this.isOnline = navigator.onLine;
        this.listeners = [];
        
        window.addEventListener('online', () => this.handleOnline());
        window.addEventListener('offline', () => this.handleOffline());
    }
    
    handleOnline() {
        this.isOnline = true;
        console.log('App is online');
        this.notifyListeners(true);
        this.syncPendingData();
    }
    
    handleOffline() {
        this.isOnline = false;
        console.log('App is offline');
        this.notifyListeners(false);
        this.showOfflineNotification();
    }
    
    addListener(callback) {
        this.listeners.push(callback);
    }
    
    notifyListeners(online) {
        this.listeners.forEach(callback => callback(online));
    }
    
    showOfflineNotification() {
        // Show offline indicator
        if ('Notification' in window && Notification.permission === 'granted') {
            new Notification('You are offline', {
                body: 'Some features may be limited',
                icon: '/icons/icon-192x192.png'
            });
        }
    }
    
    syncPendingData() {
        // Sync any pending data when coming back online
        if ('serviceWorker' in navigator && 'sync' in registration) {
            navigator.serviceWorker.ready
                .then(registration => {
                    return registration.sync.register('sync-data');
                })
                .then(() => {
                    console.log('Background sync registered');
                })
                .catch(console.error);
        }
    }
}

// Usage
const networkStatus = new NetworkStatus();

networkStatus.addListener((online) => {
    const statusElement = document.getElementById('network-status');
    if (statusElement) {
        statusElement.textContent = online ? 'Online' : 'Offline';
        statusElement.className = online ? 'online' : 'offline';
    }
    
    // Enable/disable form submissions based on network status
    const submitButtons = document.querySelectorAll('button[type="submit"]');
    submitButtons.forEach(button => {
        button.disabled = !online;
        button.title = online ? '' : 'Offline - submission disabled';
    });
});
```

### Offline Storage
```javascript
// Offline data storage with IndexedDB
class OfflineStorage {
    constructor() {
        this.dbName = 'PWAOfflineDB';
        this.version = 1;
        this.db = null;
    }
    
    async init() {
        return new Promise((resolve, reject) => {
            const request = indexedDB.open(this.dbName, this.version);
            
            request.onerror = () => reject(request.error);
            request.onsuccess = () => {
                this.db = request.result;
                resolve(this.db);
            };
            
            request.onupgradeneeded = (event) => {
                const db = event.target.result;
                
                // Create object stores for different data types
                if (!db.objectStoreNames.contains('posts')) {
                    const postsStore = db.createObjectStore('posts', { keyPath: 'id', autoIncrement: true });
                    postsStore.createIndex('timestamp', 'timestamp', { unique: false });
                }
                
                if (!db.objectStoreNames.contains('forms')) {
                    const formsStore = db.createObjectStore('forms', { keyPath: 'id', autoIncrement: true });
                    formsStore.createIndex('type', 'type', { unique: false });
                }
            };
        });
    }
    
    // Store data for offline use
    async storeData(storeName, data) {
        if (!this.db) await this.init();
        
        return new Promise((resolve, reject) => {
            const transaction = this.db.transaction([storeName], 'readwrite');
            const store = transaction.objectStore(storeName);
            const request = store.add({
                ...data,
                timestamp: Date.now(),
                synced: false
            });
            
            request.onsuccess = () => resolve(request.result);
            request.onerror = () => reject(request.error);
        });
    }
    
    // Get all unsynced data
    async getUnsyncedData(storeName) {
        if (!this.db) await this.init();
        
        return new Promise((resolve, reject) => {
            const transaction = this.db.transaction([storeName], 'readonly');
            const store = transaction.objectStore(storeName);
            const index = store.index('timestamp');
            const request = index.getAll();
            
            request.onsuccess = () => {
                const unsynced = request.result.filter(item => !item.synced);
                resolve(unsynced);
            };
            request.onerror = () => reject(request.error);
        });
    }
    
    // Mark data as synced
    async markAsSynced(storeName, id) {
        if (!this.db) await this.init();
        
        return new Promise((resolve, reject) => {
            const transaction = this.db.transaction([storeName], 'readwrite');
            const store = transaction.objectStore(storeName);
            const getRequest = store.get(id);
            
            getRequest.onsuccess = () => {
                const data = getRequest.result;
                data.synced = true;
                const updateRequest = store.put(data);
                
                updateRequest.onsuccess = () => resolve();
                updateRequest.onerror = () => reject(updateRequest.error);
            };
            getRequest.onerror = () => reject(getRequest.error);
        });
    }
}

// Usage example
const offlineStorage = new OfflineStorage();

// Store form data when offline
async function handleFormSubmit(formData) {
    if (navigator.onLine) {
        // Submit directly to server
        return submitToServer(formData);
    } else {
        // Store locally for later sync
        await offlineStorage.storeData('forms', {
            type: 'contact-form',
            data: formData,
            url: '/api/contact'
        });
        
        // Show success message for offline submission
        showMessage('Form saved offline. Will be submitted when online.');
        return true;
    }
}

// Sync pending data when online
async function syncPendingData() {
    const pendingForms = await offlineStorage.getUnsyncedData('forms');
    
    for (const form of pendingForms) {
        try {
            const response = await fetch(form.url, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(form.data)
            });
            
            if (response.ok) {
                await offlineStorage.markAsSynced('forms', form.id);
                console.log(`Synced form ${form.id}`);
            }
        } catch (error) {
            console.error(`Failed to sync form ${form.id}:`, error);
        }
    }
}
```

### Offline UI Components
```html
<!-- Offline UI components -->
<div id="offline-indicator" class="offline-indicator hidden">
    <span>🔴 You are currently offline</span>
</div>

<div id="offline-toast" class="offline-toast hidden">
    <p>You're offline. Some features may be limited.</p>
    <button onclick="dismissOfflineToast()">Dismiss</button>
</div>

<template id="offline-page">
    <div class="offline-page">
        <h1>📶 You're Offline</h1>
        <p>Don't worry! You can still:</p>
        <ul>
            <li>View previously loaded pages</li>
            <li>Access cached content</li>
            <li>Fill out forms (they'll submit when online)</li>
        </ul>
        <button onclick="window.location.reload()">Try to Reconnect</button>
    </div>
</template>

<style>
.offline-indicator {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: #ff4444;
    color: white;
    padding: 10px;
    text-align: center;
    z-index: 1000;
}

.offline-toast {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #333;
    color: white;
    padding: 15px;
    border-radius: 5px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.3);
    z-index: 1000;
}

.offline-page {
    text-align: center;
    padding: 50px 20px;
    max-width: 500px;
    margin: 0 auto;
}

.hidden {
    display: none !important;
}

.online-status {
    padding: 5px 10px;
    border-radius: 15px;
    font-size: 12px;
    font-weight: bold;
}

.online-status.online {
    background: #4CAF50;
    color: white;
}

.online-status.offline {
    background: #ff4444;
    color: white;
}
</style>

<script>
// Offline UI management
class OfflineUI {
    constructor() {
        this.indicator = document.getElementById('offline-indicator');
        this.toast = document.getElementById('offline-toast');
        this.statusElement = document.getElementById('online-status');
    }
    
    showOffline() {
        this.indicator.classList.remove('hidden');
        this.showToast('You are offline. Some features may be limited.');
        
        if (this.statusElement) {
            this.statusElement.textContent = 'Offline';
            this.statusElement.className = 'online-status offline';
        }
    }
    
    showOnline() {
        this.indicator.classList.add('hidden');
        this.showToast('You are back online!', 3000);
        
        if (this.statusElement) {
            this.statusElement.textContent = 'Online';
            this.statusElement.className = 'online-status online';
        }
    }
    
    showToast(message, duration = 5000) {
        if (!this.toast) return;
        
        this.toast.querySelector('p').textContent = message;
        this.toast.classList.remove('hidden');
        
        if (duration > 0) {
            setTimeout(() => {
                this.toast.classList.add('hidden');
            }, duration);
        }
    }
    
    showOfflinePage() {
        const template = document.getElementById('offline-page');
        const content = template.content.cloneNode(true);
        document.body.innerHTML = '';
        document.body.appendChild(content);
    }
}

const offlineUI = new OfflineUI();

// Network status listeners
window.addEventListener('online', () => offlineUI.showOnline());
window.addEventListener('offline', () => offlineUI.showOffline());

function dismissOfflineToast() {
    offlineUI.toast.classList.add('hidden');
}
</script>
```

## Background Sync

### Basic Background Sync
```javascript
// Background Sync for offline data submission
class BackgroundSyncManager {
    constructor() {
        this.registration = null;
        this.init();
    }
    
    async init() {
        if ('serviceWorker' in navigator && 'SyncManager' in window) {
            this.registration = await navigator.serviceWorker.ready;
        }
    }
    
    // Register background sync
    async registerSync(tag, data = null) {
        if (!this.registration) {
            console.warn('Background sync not supported');
            return false;
        }
        
        try {
            // Store sync data in IndexedDB
            if (data) {
                await this.storeSyncData(tag, data);
            }
            
            // Register sync
            await this.registration.sync.register(tag);
            console.log(`Background sync registered: ${tag}`);
            return true;
        } catch (error) {
            console.error('Background sync registration failed:', error);
            return false;
        }
    }
    
    // Store data for sync
    async storeSyncData(tag, data) {
        const db = await this.openDB();
        const transaction = db.transaction(['syncData'], 'readwrite');
        const store = transaction.objectStore('syncData');
        
        await store.put({
            id: tag + '-' + Date.now(),
            tag: tag,
            data: data,
            timestamp: Date.now()
        });
    }
    
    // Open IndexedDB
    async openDB() {
        return new Promise((resolve, reject) => {
            const request = indexedDB.open('SyncDB', 1);
            
            request.onerror = () => reject(request.error);
            request.onsuccess = () => resolve(request.result);
            
            request.onupgradeneeded = (event) => {
                const db = event.target.result;
                if (!db.objectStoreNames.contains('syncData')) {
                    db.createObjectStore('syncData', { keyPath: 'id' });
                }
            };
        });
    }
}

// Service Worker: Background Sync handling
self.addEventListener('sync', event => {
    console.log('Background sync triggered:', event.tag);
    
    switch (event.tag) {
        case 'sync-forms':
            event.waitUntil(syncPendingForms());
            break;
        case 'sync-posts':
            event.waitUntil(syncPendingPosts());
            break;
        default:
            console.log('Unknown sync tag:', event.tag);
    }
});

// Sync pending forms
async function syncPendingForms() {
    const db = await openSyncDB();
    const transaction = db.transaction(['syncData'], 'readonly');
    const store = transaction.objectStore('syncData');
    const index = store.index('tag');
    
    const forms = await index.getAll('sync-forms');
    
    for (const form of forms) {
        try {
            const response = await fetch(form.data.url, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(form.data.data)
            });
            
            if (response.ok) {
                // Remove synced data
                const deleteTransaction = db.transaction(['syncData'], 'readwrite');
                const deleteStore = deleteTransaction.objectStore('syncData');
                await deleteStore.delete(form.id);
                console.log('Form synced successfully:', form.id);
            }
        } catch (error) {
            console.error('Failed to sync form:', error);
        }
    }
}

async function openSyncDB() {
    return new Promise((resolve, reject) => {
        const request = indexedDB.open('SyncDB', 1);
        request.onerror = () => reject(request.error);
        request.onsuccess = () => resolve(request.result);
    });
}
```

### Periodic Background Sync
```javascript
// Periodic Background Sync (requires permission)
class PeriodicSyncManager {
    constructor() {
        this.registration = null;
        this.init();
    }
    
    async init() {
        if ('serviceWorker' in navigator && 'periodicSync' in this.registration) {
            this.registration = await navigator.serviceWorker.ready;
            
            // Check if we have permission
            const status = await navigator.permissions.query({
                name: 'periodic-background-sync'
            });
            
            if (status.state === 'granted') {
                this.setupPeriodicSync();
            }
        }
    }
    
    async setupPeriodicSync() {
        try {
            // Register periodic sync
            await this.registration.periodicSync.register('update-content', {
                minInterval: 24 * 60 * 60 * 1000 // 24 hours
            });
            console.log('Periodic sync registered');
        } catch (error) {
            console.error('Periodic sync failed:', error);
        }
    }
    
    async updateContent() {
        // Update cached content in background
        const cache = await caches.open(CACHE_NAME);
        const urlsToUpdate = [
            '/api/latest-news',
            '/api/featured-products',
            '/api/user-preferences'
        ];
        
        for (const url of urlsToUpdate) {
            try {
                const response = await fetch(url);
                if (response.ok) {
                    await cache.put(url, response);
                    console.log('Updated cache for:', url);
                }
            } catch (error) {
                console.error('Failed to update:', url, error);
            }
        }
    }
}

// Service Worker: Periodic Sync handling
self.addEventListener('periodicsync', event => {
    if (event.tag === 'update-content') {
        console.log('Periodic background sync triggered');
        event.waitUntil(updateContentInBackground());
    }
});

async function updateContentInBackground() {
    const syncManager = new PeriodicSyncManager();
    await syncManager.updateContent();
}
```

## Push Notifications

### Push Notification Setup
```javascript
// Push Notification Manager
class PushNotificationManager {
    constructor() {
        this.registration = null;
        this.subscription = null;
        this.init();
    }
    
    async init() {
        if ('serviceWorker' in navigator && 'PushManager' in window) {
            this.registration = await navigator.serviceWorker.ready;
            await this.checkSubscription();
        }
    }
    
    // Request notification permission
    async requestPermission() {
        const permission = await Notification.requestPermission();
        
        if (permission === 'granted') {
            console.log('Notification permission granted');
            return true;
        } else {
            console.log('Notification permission denied');
            return false;
        }
    }
    
    // Subscribe to push notifications
    async subscribe() {
        if (!this.registration) {
            throw new Error('Service Worker not ready');
        }
        
        try {
            this.subscription = await this.registration.pushManager.subscribe({
                userVisibleOnly: true,
                applicationServerKey: this.urlBase64ToUint8Array('YOUR_VAPID_PUBLIC_KEY')
            });
            
            // Send subscription to server
            await this.sendSubscriptionToServer(this.subscription);
            
            console.log('Push notification subscribed');
            return this.subscription;
        } catch (error) {
            if (Notification.permission === 'denied') {
                console.warn('Push notification permission denied');
            } else {
                console.error('Push subscription failed:', error);
            }
            throw error;
        }
    }
    
    // Unsubscribe from push notifications
    async unsubscribe() {
        if (!this.subscription) {
            return;
        }
        
        const success = await this.subscription.unsubscribe();
        if (success) {
            console.log('Push notification unsubscribed');
            this.subscription = null;
            
            // Notify server about unsubscribe
            await this.notifyServerAboutUnsubscribe();
        }
    }
    
    // Check current subscription
    async checkSubscription() {
        this.subscription = await this.registration.pushManager.getSubscription();
        return this.subscription !== null;
    }
    
    // Convert VAPID key
    urlBase64ToUint8Array(base64String) {
        const padding = '='.repeat((4 - base64String.length % 4) % 4);
        const base64 = (base64String + padding)
            .replace(/\-/g, '+')
            .replace(/_/g, '/');
        
        const rawData = window.atob(base64);
        const outputArray = new Uint8Array(rawData.length);
        
        for (let i = 0; i < rawData.length; ++i) {
            outputArray[i] = rawData.charCodeAt(i);
        }
        return outputArray;
    }
    
    // Send subscription to server
    async sendSubscriptionToServer(subscription) {
        const response = await fetch('/api/push-subscription', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(subscription)
        });
        
        if (!response.ok) {
            throw new Error('Failed to send subscription to server');
        }
    }
    
    // Notify server about unsubscribe
    async notifyServerAboutUnsubscribe() {
        await fetch('/api/push-unsubscribe', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' }
        });
    }
}

// Service Worker: Push notification handling
self.addEventListener('push', event => {
    console.log('Push notification received');
    
    let data = {};
    try {
        data = event.data ? event.data.json() : {};
    } catch (error) {
        data = { title: 'Default Title' };
    }
    
    const options = {
        body: data.body || 'You have a new notification',
        icon: data.icon || '/icons/icon-192x192.png',
        badge: '/icons/badge-72x72.png',
        image: data.image,
        data: data.url || '/',
        actions: [
            {
                action: 'open',
                title: 'Open App'
            },
            {
                action: 'close',
                title: 'Close'
            }
        ],
        tag: data.tag || 'general',
        requireInteraction: data.requireInteraction || false
    };
    
    event.waitUntil(
        self.registration.showNotification(data.title || 'Notification', options)
    );
});

// Handle notification clicks
self.addEventListener('notificationclick', event => {
    console.log('Notification clicked');
    
    event.notification.close();
    
    if (event.action === 'open') {
        // Open the app
        event.waitUntil(
            clients.matchAll({ type: 'window' })
                .then(clientList => {
                    // Focus existing window or open new one
                    for (const client of clientList) {
                        if (client.url === '/' && 'focus' in client) {
                            return client.focus();
                        }
                    }
                    
                    if (clients.openWindow) {
                        return clients.openWindow(event.notification.data || '/');
                    }
                })
        );
    } else if (event.action === 'close') {
        // Notification was dismissed
        console.log('Notification closed');
    } else {
        // Default click behavior
        event.waitUntil(
            clients.openWindow(event.notification.data || '/')
        );
    }
});

// Handle notification close
self.addEventListener('notificationclose', event => {
    console.log('Notification closed by user');
    // You can track notification engagement here
});
```

## App Manifest

### Web App Manifest
```json
{
    "name": "My Progressive Web App",
    "short_name": "MyPWA",
    "description": "A sample progressive web app with offline functionality",
    "start_url": "/",
    "display": "standalone",
    "background_color": "#ffffff",
    "theme_color": "#007bff",
    "orientation": "portrait-primary",
    "scope": "/",
    "lang": "en-US",
    "categories": ["business", "productivity"],
    "screenshots": [
        {
            "src": "/screenshots/mobile.png",
            "sizes": "375x667",
            "type": "image/png",
            "form_factor": "narrow"
        },
        {
            "src": "/screenshots/desktop.png",
            "sizes": "1280x720",
            "type": "image/png",
            "form_factor": "wide"
        }
    ],
    "icons": [
        {
            "src": "/icons/icon-72x72.png",
            "sizes": "72x72",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-96x96.png",
            "sizes": "96x96",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-128x128.png",
            "sizes": "128x128",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-144x144.png",
            "sizes": "144x144",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-152x152.png",
            "sizes": "152x152",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-192x192.png",
            "sizes": "192x192",
            "type": "image/png",
            "purpose": "any maskable"
        },
        {
            "src": "/icons/icon-384x384.png",
            "sizes": "384x384",
            "type": "image/png",
            "purpose": "any"
        },
        {
            "src": "/icons/icon-512x512.png",
            "sizes": "512x512",
            "type": "image/png",
            "purpose": "any maskable"
        }
    ],
    "shortcuts": [
        {
            "name": "New Post",
            "short_name": "Post",
            "description": "Create a new post",
            "url": "/new-post",
            "icons": [
                {
                    "src": "/icons/shortcut-new.png",
                    "sizes": "96x96",
                    "type": "image/png"
                }
            ]
        },
        {
            "name": "Settings",
            "short_name": "Settings",
            "description": "App settings",
            "url": "/settings",
            "icons": [
                {
                    "src": "/icons/shortcut-settings.png",
                    "sizes": "96x96",
                    "type": "image/png"
                }
            ]
        }
    ]
}
```

### Install Prompt
```javascript
// Install prompt handling
class InstallManager {
    constructor() {
        this.deferredPrompt = null;
        this.installButton = null;
        this.init();
    }
    
    init() {
        // Listen for beforeinstallprompt event
        window.addEventListener('beforeinstallprompt', (e) => {
            console.log('beforeinstallprompt event fired');
            
            // Prevent Chrome 67 and earlier from automatically showing the prompt
            e.preventDefault();
            
            // Stash the event so it can be triggered later
            this.deferredPrompt = e;
            
            // Show install button
            this.showInstallButton();
        });
        
        // Listen for app installed event
        window.addEventListener('appinstalled', (evt) => {
            console.log('PWA was installed');
            this.hideInstallButton();
            this.deferredPrompt = null;
            
            // Track installation
            this.trackInstallation();
        });
    }
    
    showInstallButton() {
        // Create or show install button
        if (!this.installButton) {
            this.installButton = document.createElement('button');
            this.installButton.id = 'install-button';
            this.installButton.textContent = 'Install App';
            this.installButton.className = 'install-button';
            this.installButton.addEventListener('click', () => this.installApp());
            
            document.body.appendChild(this.installButton);
        }
        
        this.installButton.style.display = 'block';
    }
    
    hideInstallButton() {
        if (this.installButton) {
            this.installButton.style.display = 'none';
        }
    }
    
    async installApp() {
        if (!this.deferredPrompt) {
            return;
        }
        
        // Show the install prompt
        this.deferredPrompt.prompt();
        
        // Wait for the user to respond to the prompt
        const { outcome } = await this.deferredPrompt.userChoice;
        
        console.log(`User response to the install prompt: ${outcome}`);
        
        // We've used the prompt, and can't use it again, throw it away
        this.deferredPrompt = null;
        
        // Hide the install button
        this.hideInstallButton();
    }
    
    trackInstallation() {
        // Send installation event to analytics
        if ('ga' in window) {
            ga('send', 'event', 'PWA', 'install');
        }
    }
    
    // Check if app is running in standalone mode
    isStandalone() {
        return window.matchMedia('(display-mode: standalone)').matches || 
               window.navigator.standalone === true;
    }
}

// Initialize install manager
const installManager = new InstallManager();

// CSS for install button
const installButtonStyles = `
.install-button {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 25px;
    cursor: pointer;
    box-shadow: 0 2px 10px rgba(0,0,0,0.3);
    z-index: 1000;
    font-size: 14px;
}

.install-button:hover {
    background: #0056b3;
}

@media (max-width: 768px) {
    .install-button {
        bottom: 10px;
        right: 10px;
        padding: 8px 16px;
        font-size: 12px;
    }
}
`;

// Add styles to document
const styleSheet = document.createElement('style');
styleSheet.textContent = installButtonStyles;
document.head.appendChild(styleSheet);
```

## Advanced PWA Features

### Offline Analytics
```javascript
// Offline analytics tracking
class OfflineAnalytics {
    constructor() {
        this.queue = [];
        this.isOnline = navigator.onLine;
        this.init();
    }
    
    init() {
        // Load existing queue from storage
        this.loadQueue();
        
        // Listen for online/offline events
        window.addEventListener('online', () => this.flushQueue());
        window.addEventListener('offline', () => {
            this.isOnline = false;
        });
    }
    
    // Track event (works offline)
    track(event, data = {}) {
        const eventData = {
            event,
            data,
            timestamp: Date.now(),
            userAgent: navigator.userAgent,
            url: window.location.href
        };
        
        if (this.isOnline) {
            this.sendEvent(eventData);
        } else {
            this.queueEvent(eventData);
        }
    }
    
    // Queue event for later sending
    queueEvent(eventData) {
        this.queue.push(eventData);
        this.saveQueue();
        console.log('Event queued (offline):', eventData.event);
    }
    
    // Send event to analytics server
    async sendEvent(eventData) {
        try {
            const response = await fetch('/api/analytics', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(eventData)
            });
            
            if (!response.ok) {
                throw new Error('Analytics server error');
            }
            
            console.log('Event sent:', eventData.event);
        } catch (error) {
            console.error('Failed to send event:', error);
            this.queueEvent(eventData);
        }
    }
    
    // Flush queued events when online
    async flushQueue() {
        this.isOnline = true;
        
        while (this.queue.length > 0) {
            const eventData = this.queue.shift();
            await this.sendEvent(eventData);
        }
        
        this.saveQueue();
    }
    
    // Save queue to localStorage
    saveQueue() {
        try {
            localStorage.setItem('analyticsQueue', JSON.stringify(this.queue));
        } catch (error) {
            console.error('Failed to save analytics queue:', error);
        }
    }
    
    // Load queue from localStorage
    loadQueue() {
        try {
            const saved = localStorage.getItem('analyticsQueue');
            if (saved) {
                this.queue = JSON.parse(saved);
            }
        } catch (error) {
            console.error('Failed to load analytics queue:', error);
        }
    }
}

// Usage
const analytics = new OfflineAnalytics();

// Track page views
analytics.track('pageview', {
    page: window.location.pathname,
    title: document.title
});

// Track user interactions
document.addEventListener('click', (event) => {
    if (event.target.matches('button, a')) {
        analytics.track('click', {
            element: event.target.tagName,
            text: event.target.textContent,
            href: event.target.href
        });
    }
});

// Track form submissions
document.addEventListener('submit', (event) => {
    analytics.track('form_submit', {
        formId: event.target.id,
        formAction: event.target.action
    });
});
```

### Advanced Caching Strategies
```javascript
// Advanced caching with versioning and intelligent updates
class AdvancedCacheManager {
    constructor() {
        this.currentVersion = 'v3';
        this.cacheConfig = {
            static: {
                name: 'static-' + this.currentVersion,
                strategy: 'cache-first',
                urls: [
                    '/',
                    '/styles/main.css',
                    '/scripts/app.js',
                    '/manifest.json'
                ]
            },
            images: {
                name: 'images-' + this.currentVersion,
                strategy: 'cache-first',
                urls: [
                    '/images/',
                    '/icons/'
                ]
            },
            api: {
                name: 'api-' + this.currentVersion,
                strategy: 'network-first',
                urls: [
                    '/api/'
                ]
            }
        };
    }
    
    // Precache during install
    async precache() {
        const cacheNames = Object.values(this.cacheConfig).map(config => config.name);
        const allUrls = Object.values(this.cacheConfig).flatMap(config => config.urls);
        
        const cache = await caches.open(this.cacheConfig.static.name);
        await cache.addAll(allUrls);
        
        console.log('Precached resources:', allUrls);
    }
    
    // Intelligent cache updating
    async updateCaches() {
        for (const [type, config] of Object.entries(this.cacheConfig)) {
            await this.updateCacheType(type, config);
        }
    }
    
    async updateCacheType(type, config) {
        const cache = await caches.open(config.name);
        const cachedRequests = await cache.keys();
        
        for (const request of cachedRequests) {
            try {
                const networkResponse = await fetch(request);
                
                if (networkResponse.status === 200) {
                    // Update with fresh content
                    await cache.put(request, networkResponse);
                    console.log(`Updated cache for: ${request.url}`);
                }
            } catch (error) {
                console.log(`Failed to update: ${request.url}`);
            }
        }
    }
    
    // Cache health check
    async checkCacheHealth() {
        const results = {};
        
        for (const [type, config] of Object.entries(this.cacheConfig)) {
            const cache = await caches.open(config.name);
            const requests = await cache.keys();
            
            results[type] = {
                size: requests.length,
                urls: requests.map(req => req.url),
                lastUpdated: Date.now()
            };
        }
        
        return results;
    }
    
    // Clear outdated caches
    async cleanupOldCaches() {
        const cacheNames = await caches.keys();
        const currentCacheNames = Object.values(this.cacheConfig).map(config => config.name);
        
        for (const cacheName of cacheNames) {
            if (!currentCacheNames.includes(cacheName)) {
                await caches.delete(cacheName);
                console.log('Deleted old cache:', cacheName);
            }
        }
    }
}
```

## Testing & Debugging

### PWA Testing Tools
```javascript
// PWA testing and debugging utilities
class PWATester {
    constructor() {
        this.testResults = {};
    }
    
    // Run comprehensive PWA tests
    async runAllTests() {
        console.log('Running PWA tests...');
        
        await this.testServiceWorker();
        await this.testCache();
        await this.testManifest();
        await this.testOffline();
        await this.testInstallability();
        
        this.generateReport();
    }
    
    // Test Service Worker
    async testServiceWorker() {
        const results = {
            passed: 0,
            failed: 0,
            tests: []
        };
        
        // Test 1: Service Worker support
        if ('serviceWorker' in navigator) {
            results.tests.push({ name: 'Service Worker Support', passed: true });
            results.passed++;
        } else {
            results.tests.push({ name: 'Service Worker Support', passed: false });
            results.failed++;
        }
        
        // Test 2: Service Worker registration
        try {
            const registration = await navigator.serviceWorker.ready;
            results.tests.push({ name: 'Service Worker Registered', passed: true });
            results.passed++;
        } catch (error) {
            results.tests.push({ name: 'Service Worker Registered', passed: false, error: error.message });
            results.failed++;
        }
        
        this.testResults.serviceWorker = results;
    }
    
    // Test Cache API
    async testCache() {
        const results = {
            passed: 0,
            failed: 0,
            tests: []
        };
        
        // Test 1: Cache API support
        if ('caches' in window) {
            results.tests.push({ name: 'Cache API Support', passed: true });
            results.passed++;
        } else {
            results.tests.push({ name: 'Cache API Support', passed: false });
            results.failed++;
        }
        
        // Test 2: Cache operations
        try {
            const testCache = await caches.open('pwa-test-cache');
            await testCache.put('/test', new Response('test data'));
            const response = await testCache.match('/test');
            
            if (response) {
                results.tests.push({ name: 'Cache Operations', passed: true });
                results.passed++;
            } else {
                results.tests.push({ name: 'Cache Operations', passed: false });
                results.failed++;
            }
            
            await caches.delete('pwa-test-cache');
        } catch (error) {
            results.tests.push({ name: 'Cache Operations', passed: false, error: error.message });
            results.failed++;
        }
        
        this.testResults.cache = results;
    }
    
    // Test Web App Manifest
    async testManifest() {
        const results = {
            passed: 0,
            failed: 0,
            tests: []
        };
        
        // Test 1: Manifest link exists
        const manifestLink = document.querySelector('link[rel="manifest"]');
        if (manifestLink) {
            results.tests.push({ name: 'Manifest Link', passed: true });
            results.passed++;
        } else {
            results.tests.push({ name: 'Manifest Link', passed: false });
            results.failed++;
        }
        
        // Test 2: Manifest content
        if (manifestLink) {
            try {
                const response = await fetch(manifestLink.href);
                const manifest = await response.json();
                
                if (manifest.name && manifest.short_name) {
                    results.tests.push({ name: 'Manifest Content', passed: true });
                    results.passed++;
                } else {
                    results.tests.push({ name: 'Manifest Content', passed: false });
                    results.failed++;
                }
            } catch (error) {
                results.tests.push({ name: 'Manifest Content', passed: false, error: error.message });
                results.failed++;
            }
        }
        
        this.testResults.manifest = results;
    }
    
    // Test offline functionality
    async testOffline() {
        const results = {
            passed: 0,
            failed: 0,
            tests: []
        };
        
        // Test 1: Offline detection
        if ('onLine' in navigator) {
            results.tests.push({ name: 'Offline Detection', passed: true });
            results.passed++;
        } else {
            results.tests.push({ name: 'Offline Detection', passed: false });
            results.failed++;
        }
        
        // Test 2: Service Worker offline handling
        // This would require more complex testing with mocked network requests
        
        this.testResults.offline = results;
    }
    
    // Test installability
    async testInstallability() {
        const results = {
            passed: 0,
            failed: 0,
            tests: []
        };
        
        // Test 1: BeforeInstallPrompt event
        let beforeInstallPromptFired = false;
        const listener = () => { beforeInstallPromptFired = true; };
        window.addEventListener('beforeinstallprompt', listener);
        
        // Note: This event only fires under specific conditions
        results.tests.push({ 
            name: 'Install Prompt Available', 
            passed: 'unknown', 
            note: 'This test requires specific conditions to pass' 
        });
        
        window.removeEventListener('beforeinstallprompt', listener);
        
        this.testResults.installability = results;
    }
    
    // Generate test report
    generateReport() {
        const report = {
            timestamp: new Date().toISOString(),
            url: window.location.href,
            results: this.testResults,
            summary: this.getSummary()
        };
        
        console.log('PWA Test Report:', report);
        this.displayReport(report);
        
        return report;
    }
    
    getSummary() {
        let totalTests = 0;
        let totalPassed = 0;
        
        for (const category in this.testResults) {
            totalTests += this.testResults[category].tests.length;
            totalPassed += this.testResults[category].passed;
        }
        
        return {
            totalTests,
            totalPassed,
            totalFailed: totalTests - totalPassed,
            score: Math.round((totalPassed / totalTests) * 100)
        };
    }
    
    displayReport(report) {
        const reportElement = document.createElement('div');
        reportElement.id = 'pwa-test-report';
        reportElement.style.cssText = `
            position: fixed;
            top: 10px;
            right: 10px;
            background: white;
            border: 2px solid #007bff;
            border-radius: 5px;
            padding: 15px;
            max-width: 400px;
            max-height: 500px;
            overflow-y: auto;
            z-index: 10000;
            font-family: Arial, sans-serif;
            font-size: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        `;
        
        let html = `<h3>PWA Test Report</h3>`;
        html += `<p>Score: ${report.summary.score}%</p>`;
        html += `<p>Passed: ${report.summary.totalPassed}/${report.summary.totalTests}</p>`;
        
        for (const category in report.results) {
            html += `<h4>${category}</h4>`;
            html += `<ul>`;
            
            report.results[category].tests.forEach(test => {
                const status = test.passed === true ? '✅' : test.passed === false ? '❌' : '❓';
                html += `<li>${status} ${test.name}`;
                if (test.error) html += ` - ${test.error}`;
                if (test.note) html += ` (${test.note})`;
                html += `</li>`;
            });
            
            html += `</ul>`;
        }
        
        reportElement.innerHTML = html;
        document.body.appendChild(reportElement);
    }
}

// Run tests when in development
if (process.env.NODE_ENV === 'development') {
    const tester = new PWATester();
    tester.runAllTests();
}
```

## Best Practices

### Performance Optimization
```javascript
// Performance optimization for PWAs
class PWAPerformance {
    constructor() {
        this.metrics = {};
        this.init();
    }
    
    init() {
        this.trackCoreWebVitals();
        this.optimizeImages();
        this.lazyLoadContent();
    }
    
    // Track Core Web Vitals
    trackCoreWebVitals() {
        // Largest Contentful Paint
        const lcpObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            const lastEntry = entries[entries.length - 1];
            this.metrics.lcp = lastEntry.renderTime || lastEntry.loadTime;
            console.log('LCP:', this.metrics.lcp);
        });
        lcpObserver.observe({ entryTypes: ['largest-contentful-paint'] });
        
        // First Input Delay
        const fidObserver = new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            entries.forEach(entry => {
                this.metrics.fid = entry.processingStart - entry.startTime;
                console.log('FID:', this.metrics.fid);
            });
        });
        fidObserver.observe({ entryTypes: ['first-input'] });
        
        // Cumulative Layout Shift
        let clsValue = 0;
        let clsEntries = [];
        
        const clsObserver = new PerformanceObserver((entryList) => {
            for (const entry of entryList.getEntries()) {
                if (!entry.hadRecentInput) {
                    clsEntries.push(entry);
                    clsValue += entry.value;
                }
            }
            this.metrics.cls = clsValue;
            console.log('CLS:', this.metrics.cls);
        });
        clsObserver.observe({ entryTypes: ['layout-shift'] });
    }
    
    // Optimize images for PWA
    optimizeImages() {
        // Use WebP format when supported
        if (this.supportsWebP()) {
            this.convertImagesToWebP();
        }
        
        // Lazy load images
        this.lazyLoadImages();
    }
    
    supportsWebP() {
        return document.createElement('canvas').toDataURL('image/webp').indexOf('data:image/webp') === 0;
    }
    
    convertImagesToWebP() {
        const images = document.querySelectorAll('img[data-src]');
        images.forEach(img => {
            const src = img.getAttribute('data-src');
            if (src && src.endsWith('.jpg') || src.endsWith('.png')) {
                img.src = src.replace(/\.(jpg|png)$/, '.webp');
            }
        });
    }
    
    lazyLoadImages() {
        const imageObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const img = entry.target;
                    img.src = img.dataset.src;
                    img.classList.remove('lazy');
                    imageObserver.unobserve(img);
                }
            });
        });
        
        document.querySelectorAll('img[data-src]').forEach(img => {
            imageObserver.observe(img);
        });
    }
    
    lazyLoadContent() {
        // Lazy load non-critical content
        const contentObserver = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const element = entry.target;
                    this.loadContent(element);
                    contentObserver.unobserve(element);
                }
            });
        });
        
        document.querySelectorAll('[data-lazy]').forEach(element => {
            contentObserver.observe(element);
        });
    }
    
    async loadContent(element) {
        const url = element.dataset.lazy;
        if (url) {
            try {
                const response = await fetch(url);
                const content = await response.text();
                element.innerHTML = content;
                element.removeAttribute('data-lazy');
            } catch (error) {
                console.error('Failed to lazy load content:', error);
            }
        }
    }
}

// Initialize performance tracking
const pwaPerformance = new PWAPerformance();
```

### Security Best Practices
```javascript
// Security considerations for PWAs
class PWASecurity {
    constructor() {
        this.init();
    }
    
    init() {
        this.validateHTTPS();
        this.setSecurityHeaders();
        this.preventClickjacking();
        this.validateExternalLinks();
    }
    
    validateHTTPS() {
        if (location.protocol !== 'https:' && location.hostname !== 'localhost') {
            console.error('PWA must be served over HTTPS');
            // Redirect to HTTPS or show warning
        }
    }
    
    setSecurityHeaders() {
        // Note: These headers should be set server-side
        // This is just for demonstration
        const requiredHeaders = {
            'Content-Security-Policy': "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'",
            'X-Content-Type-Options': 'nosniff',
            'X-Frame-Options': 'DENY',
            'X-XSS-Protection': '1; mode=block',
            'Strict-Transport-Security': 'max-age=31536000; includeSubDomains'
        };
        
        console.log('Required security headers:', requiredHeaders);
    }
    
    preventClickjacking() {
        // Prevent embedding in iframes
        if (window !== window.top) {
            window.top.location = window.location;
        }
    }
    
    validateExternalLinks() {
        document.addEventListener('click', (event) => {
            const link = event.target.closest('a');
            if (link && link.href && link.target === '_blank') {
                // Add rel="noopener" to prevent security issues
                link.rel = 'noopener';
            }
        });
    }
    
    // Validate service worker scope
    validateServiceWorkerScope(scope) {
        const currentOrigin = window.location.origin;
        if (!scope.startsWith(currentOrigin)) {
            console.error('Service worker scope must be within app origin');
            return false;
        }
        return true;
    }
    
    // Sanitize user input for offline storage
    sanitizeForStorage(data) {
        // Basic XSS prevention
        if (typeof data === 'string') {
            return data
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#x27;');
        }
        return data;
    }
}

// Initialize security
const pwaSecurity = new PWASecurity();
```

This comprehensive guide covers Progressive Web Apps from basic setup to advanced offline functionality. Remember to test your PWA across different devices and network conditions, and always follow security best practices when implementing service workers and caching strategies.