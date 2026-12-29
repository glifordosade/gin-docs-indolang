---
title: "Routing"
sidebar:
  order: 3
---

Gin menyediakan sistem routing powerful yang dibangun di atas [httprouter](https://github.com/julienschmidt/httprouter) untuk pencocokan URL berperforma tinggi. Di balik layar, httprouter menggunakan [radix tree](https://en.wikipedia.org/wiki/Radix_tree) (juga disebut compressed trie) untuk menyimpan dan mencari route, yang berarti pencocokan route sangat cepat dan tidak memerlukan alokasi memori per pencarian. Ini menjadikan Gin salah satu framework web Go tercepat yang tersedia.

Route didaftarkan dengan memanggil method HTTP pada engine (atau grup route) dan menyediakan pola URL beserta satu atau lebih fungsi handler:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/hello", func(c *gin.Context) {
    c.String(http.StatusOK, "Hello, World!")
  })

  router.POST("/users", func(c *gin.Context) {
    name := c.PostForm("name")
    c.JSON(http.StatusCreated, gin.H{"user": name})
  })

  router.Run(":8080")
}
```

## Menampilkan daftar route terdaftar

`router.Routes()` mengembalikan method, path, dan nama handler dari setiap route yang terdaftar, termasuk route dalam grup. Contoh ini menampilkannya melalui sebuah endpoint:

```go
router.GET("/routes", func(c *gin.Context) {
  routes := []gin.H{}
  for _, route := range router.Routes() {
    routes = append(routes, gin.H{
      "method":  route.Method,
      "path":    route.Path,
      "handler": route.Handler,
    })
  }
  c.JSON(http.StatusOK, routes)
})
```

## Dalam bagian ini

Halaman-halaman di bawah ini membahas setiap topik routing secara detail:

- [**Menggunakan method HTTP**](./http-method/) -- Mendaftarkan route untuk GET, POST, PUT, DELETE, PATCH, HEAD, dan OPTIONS.
- [**Menggunakan method QUERY**](./query-method/) -- Kirim query di dalam body request dengan method QUERY (v1.13+).
- [**Parameter di path**](./param-in-path/) -- Menangkap segmen dinamis dari path URL (misal `/user/:name`).
- [**Parameter querystring**](./querystring-param/) -- Membaca nilai query string dari URL request.
- [**Query dan post form**](./query-and-post-form/) -- Mengakses data query string dan POST form dalam handler yang sama.
- [**Map sebagai querystring atau postform**](./map-as-querystring-or-postform/) -- Mengikat parameter map dari query string atau POST form.
- [**Form multipart/urlencoded**](./multipart-urlencoded-form/) -- Melakukan parse body `multipart/form-data` dan `application/x-www-form-urlencoded`.
- [**Unggah file**](./upload-file/) -- Menangani unggahan file tunggal dan banyak.
- [**Mengelompokkan route**](./grouping-routes/) -- Mengorganisasi route di bawah prefix umum dengan middleware bersama.
- [**Redirect**](./redirects/) -- Melakukan redirect HTTP dan tingkat router.
