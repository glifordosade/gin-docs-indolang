---
title: "Rendering PDF"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) menulis data PDF ke response dan mengatur `Content-Type` menjadi `application/pdf`. Method ini menerima dokumen lengkap sebagai `[]byte`, misalnya dari library PDF atau file. Gin sendiri tidak membuat PDF.

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Display the PDF in the browser
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // Download the PDF as a file
  router.GET("/report/download", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.Header("Content-Disposition", `attachment; filename="report.pdf"`)
    c.PDF(http.StatusOK, data)
  })

  router.Run(":8080")
}
```

Browser biasanya langsung menampilkan response PDF. Agar browser mengunduhnya, atur header `Content-Disposition` menjadi `attachment` sebelum memanggil `c.PDF()`.

## Uji coba

Letakkan file PDF bernama `report.pdf` di direktori tempat Anda menjalankan program, lalu periksa header response:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` membutuhkan seluruh dokumen di memori. Untuk file besar, gunakan `c.File()`, `c.FileAttachment()`, atau `c.DataFromReader()`.
:::

## Lihat juga

- [Menyajikan data dari file](/id/docs/rendering/serving-data-from-file/)
- [Menyajikan data dari reader](/id/docs/rendering/serving-data-from-reader/)
