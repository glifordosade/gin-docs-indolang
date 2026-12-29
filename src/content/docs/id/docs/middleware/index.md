---
title: "Middleware"
sidebar:
  order: 0
---

Middleware di Gin menyediakan cara untuk memproses request HTTP sebelum mencapai handler route. Fungsi middleware memiliki signature yang sama dengan handler route -- `gin.HandlerFunc` -- dan biasanya memanggil `c.Next()` untuk meneruskan kontrol ke handler berikutnya dalam rantai.

## Cara kerja middleware

Gin menggunakan **model onion** untuk eksekusi middleware. Setiap middleware berjalan dalam dua fase:

1. **Pre-handler** -- kode sebelum `c.Next()` berjalan sebelum handler route.
2. **Post-handler** -- kode setelah `c.Next()` berjalan setelah handler route selesai.

Ini berarti middleware membungkus handler seperti lapisan bawang. Middleware pertama yang dipasang adalah lapisan terluar.

```go
func Logger() gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()

    // Pre-handler phase
    c.Next()

    // Post-handler phase
    latency := time.Since(start)
    log.Printf("Request took %v", latency)
  }
}
```

## Memasang middleware

Ada tiga cara untuk memasang middleware di Gin:

```go
// 1. Global -- applies to all routes
router := gin.New()
router.Use(Logger(), Recovery())

// 2. Group -- applies to all routes in the group
v1 := router.Group("/v1")
v1.Use(AuthRequired())
{
  v1.GET("/users", listUsers)
}

// 3. Per-route -- applies to a single route
router.GET("/benchmark", BenchmarkMiddleware(), benchHandler)
```

Middleware yang dipasang pada cakupan yang lebih luas berjalan terlebih dahulu. Dalam contoh di atas, request ke `GET /v1/users` akan mengeksekusi `Logger` lalu `Recovery` lalu `AuthRequired` lalu `listUsers`.

## Dalam bagian ini

- [**Menggunakan middleware**](./using-middleware/) -- Memasang middleware secara global, ke grup, atau route individual
- [**Middleware kustom**](./custom-middleware/) -- Menulis fungsi middleware Anda sendiri
- [**Menggunakan middleware BasicAuth**](./using-basicauth-middleware/) -- Autentikasi HTTP Basic
- [**Goroutine di dalam middleware**](./goroutines-inside-a-middleware/) -- Menjalankan tugas latar belakang dengan aman dari middleware
- [**Konfigurasi HTTP kustom**](../server-config/custom-http-config/) -- Sesuaikan timeout dan batas server
- [**Header keamanan**](./security-headers/) -- Mengatur header keamanan umum
