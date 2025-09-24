
# Documentation for pdfkit

This documentation provides a guide for using the `pdfkit` library in a Node.js environment to generate PDF documents dynamically. It is intended for developers who are new to `pdfkit` and want to get started quickly.

## 1. Introduction to pdfkit

`pdfkit` is a PDF generation library for Node.js and the browser that makes creating complex, multi-page, printable documents easy. It is written in pure CoffeeScript, but can be used in JavaScript as well. The API is designed to be simple and chainable, and it includes features like text wrapping, image embedding, and vector graphics.

## 2. Installation

To use `pdfkit` in your Node.js project, you first need to install it using npm.

```bash
npm install pdfkit
```

## 3. Getting Started

Let's start with a simple "Hello World" example. The following code will create a new PDF document and add the text "Hello World" to it.

```javascript
const PDFDocument = require('pdfkit');
const fs = require('fs');

// Create a document
const doc = new PDFDocument();

// Pipe its output to a file
doc.pipe(fs.createWriteStream('output.pdf'));

// Add content to the document
doc.fontSize(25).text('Hello World!', 100, 100);

// Finalize the PDF and end the stream
doc.end();
```

## 4. Basic Concepts

### 4.1. Creating a New Document

To create a new PDF document, you need to create an instance of the `PDFDocument` class.

```javascript
const PDFDocument = require('pdfkit');

const doc = new PDFDocument();
```

You can also set the size and margins of the document.

```javascript
const doc = new PDFDocument({ size: 'A4', margin: 50 });
```

### 4.2. Piping the Output

The output of the `pdfkit` document is a stream. You can pipe this stream to a file or to a response object in an Express application.

**Piping to a file:**

```javascript
const fs = require('fs');
doc.pipe(fs.createWriteStream('output.pdf'));
```

**Piping to an Express response:**

```javascript
app.get('/pdf', (req, res) => {
    const doc = new PDFDocument();
    doc.pipe(res);
    // ... add content to the PDF
    doc.end();
});
```

### 4.3. Adding Text and Styling

You can add text to the document using the `text()` method. You can also set the font size, font family, and color of the text.

```javascript
doc.fontSize(25).text('Some text with an embedded font!', 100, 100);
```

### 4.4. Adding Images

You can add images to the document using the `image()` method. `pdfkit` supports JPEG and PNG formats.

```javascript
doc.image('path/to/image.png', {
   fit: [250, 300],
   align: 'center',
   valign: 'center'
});
```

## 5. Advanced Concepts

### 5.1. Creating Tables

`pdfkit` does not have a built-in table feature, but you can create tables by drawing lines and adding text manually. The following is an example of how to create a simple table.

```javascript
const tableTop = 270;
const itemX = 50;
const descriptionX = 150;
const quantityX = 300;
const priceX = 370;
const totalX = 450;

doc
  .fontSize(10)
  .text('Item', itemX, tableTop, {bold: true})
  .text('Description', descriptionX, tableTop)
  .text('Quantity', quantityX, tableTop)
  .text('Price', priceX, tableTop)
  .text('Total', totalX, tableTop);
```

### 5.2. Headers and Footers

You can add headers and footers to each page of the document by using the `page` event.

```javascript
doc.on('pageAdded', () => {
    doc.fontSize(10).text('Page ' + doc.page.count, {
        align: 'center'
    });
});
```

### 5.3. Pagination

`pdfkit` automatically handles pagination. When the content exceeds the current page, a new page is added. You can also add a new page manually using the `addPage()` method.

```javascript
doc.addPage();
```

## 6. Putting it all together: Creating an Invoice

Now let's create a complete invoice using the concepts we have learned. We will use the data from the `data/orders.json` file and the code from the `pdfInvoice.js` file.

### 6.1. The Data

First, let's look at the structure of our data in `data/orders.json`.

```json
[
  {
  "Transaction_Id": "TXN00123456",
  "Customer_Name": "John Doe",
  "Customer_Address": "123 Main Street, Dhaka",
  "Customer_Location": "Dhaka",
  "Customer_Region": "Bangladesh",
  "Price_Subtotal": 33000,
  "Price_Tax_Percentise": 5,
  "Shipping_Cost": 100,
  "Total": 34750,
  "Payment_CardHolder_Name": "John Doe",
  "Payment_Card_Number": "**** **** **** 1234",
  "Payment_Card_Expiry_Date": "12/27",
  "Products": [
    {
      "name": "Wireless Mouse",
      "price": 750,
      "quantity": 2
    },
    {
      "name": "Wireless Keyboard",
      "price": 7500,
      "quantity": 3
    },
    {
      "name": "Monitor",
      "price": 9000,
      "quantity": 1
    }
  ]
}
]
```

### 6.2. The Code

The following code from `pdfInvoice.js` generates an invoice from an order object.

```javascript
const PDFDocument = require("pdfkit");
const path = require("path");

const A4_HEIGHT_PT = 841.89; // approx A4 page height in points
const MARGIN = 50;

function generateInvoicePDF(order, res) {
  const doc = new PDFDocument({ size: "A4", margin: MARGIN });

  // Set headers to prompt download
  res.setHeader("Content-Type", "application/pdf");
  res.setHeader("Content-Disposition", `attachment; filename=Invoice_${order.Transaction_Id}.pdf`);

  doc.pipe(res);

  const pageWidth = doc.page.width;
  const usableWidth = pageWidth - 2 * MARGIN;

  // Table layout constants
  const itemX = MARGIN;
  const unitPriceX = 280;
  const quantityX = 370;
  const totalX = 450;
  const rowHeightBase = 25;

  let y = 0;

  // Draw header - reuseable for first page and new pages
  function drawHeader() {
    y = MARGIN;

    doc.font("Times-BoldItalic").fontSize(32).text("INVOICE", MARGIN, y, { align: "left" });

    // Logo top right
    const logoPath = path.join(__dirname, "static", "logo_main.png");
    try {
      const logoWidth = 60;
      const logoHeight = 60;
      const x = pageWidth - doc.page.margins.right - logoWidth;
      const logoY = y - 10;
      doc.image(logoPath, x, logoY, { width: logoWidth, height: logoHeight });
    } catch (err) {
      // ignore
    }

    y += 60;

    // Company Info left
    doc.font("Helvetica-Bold").fontSize(10);
    doc.text("ABC E-Commerce Company", MARGIN, y);
    doc.font("Helvetica")
      .text("123 Business Rd.", MARGIN, y + 15)
      .text("City, Region, Country", MARGIN, y + 30)
      .text("Phone: +123 456 7890", MARGIN, y + 45)
      .text("Email: support@ecommerce.com", MARGIN, y + 60);

    // Customer Info right side
    doc.font("Helvetica-Bold").fontSize(12).text("Bill To:", 350, y);
    doc.font("Helvetica").fontSize(10);
    doc.text(order.Customer_Name, 350, y + 15);
    doc.text(order.Customer_Address || "", 350, y + 30);
    doc.text(`${order.Customer_Location || ""}, ${order.Customer_Region || ""}`, 350, y + 45);

    y += 90;

    // Invoice info below
    doc.font("Helvetica-Bold").fontSize(12).text(`Invoice Number: ${order.Transaction_Id}`, MARGIN, y);
    const date = new Date();
    const formattedDate = `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}-${String(date.getDate()).padStart(2, "0")}`;
    doc.font("Helvetica").text(`Date: ${formattedDate}`, MARGIN, y + 15);

    y += 50;

    // Table header background
    doc.rect(itemX - 2, y - 15, 520, 25).fill("#eeeeee");

    // Table headers
    doc.fillColor("#000000").font("Helvetica-Bold").fontSize(11);
    doc.text("Product", itemX + 5, y - 12, { width: unitPriceX - itemX - 10, align: "left" });
    doc.text("Unit Price", unitPriceX + 5, y - 12, { width: quantityX - unitPriceX - 10, align: "right" });
    doc.text("Quantity", quantityX + 5, y - 12, { width: totalX - quantityX - 10, align: "right" });
    doc.text("Total", totalX + 5, y - 12, { width: 70, align: "right" });

    y += 10;
    doc.font("Helvetica").fontSize(10);
  }

  // Call first header draw
  drawHeader();

  doc.font("Helvetica").fontSize(10);

  // Max content height before footer (reserve footer space)
  const footerReserve = 100;
  const maxY = A4_HEIGHT_PT - MARGIN - footerReserve;

  function addNewPage() {
    doc.addPage();
    drawHeader();
  }

  // Draw each product row, handle page breaks and wrapped product names
  doc.font("Helvetica").fontSize(10);
  order.Products.forEach((product, i) => {
    const productName = product.name;

    // Calculate product name height with wrapping
    const productNameHeight = doc.heightOfString(productName, { width: unitPriceX - itemX - 10, align: "left" });

    const rowHeight = Math.max(productNameHeight, rowHeightBase);

    // Check if next row fits on current page, else add page
    if (y + rowHeight > maxY) {
      addNewPage();
    }

    // Alternating row background
    if (i % 2 === 0) {
      doc.rect(itemX - 2, y - 8, 520, rowHeight).fill("#f4f4f4");
      doc.fillColor("#000000");
    }

    // Draw product name wrapped
    doc.text(productName, itemX + 5, y, { width: unitPriceX - itemX - 10, align: "left" });

    // Vertically center qty/price/total relative to row height
    const valignOffset = (rowHeight - rowHeightBase) / 2;

    doc.text(`$${product.price.toFixed(2)}`, unitPriceX + 5, y + valignOffset, { width: quantityX - unitPriceX - 10, align: "right" });
    doc.text(product.quantity.toString(), quantityX + 5, y + valignOffset, { width: totalX - quantityX - 10, align: "right" });
    doc.text(`$${(product.price * product.quantity).toFixed(2)}`, totalX + 5, y + valignOffset, { width: 70, align: "right" });

    y += rowHeight;
  });

  // After products, add some spacing before totals
  y += 30;

  // Check if enough space for totals block, else new page
  const totalsBlockHeight = 120;
  if (y + totalsBlockHeight > maxY) {
    addNewPage();
  }

// Adjusted X positions for totals block to start more left
const labelX = 340;
const valueX = 470;

doc.font("Helvetica-Bold").fontSize(11);
doc.text("Subtotal:", labelX, y, { align: "right", width: valueX - labelX - 10 });
doc.font("Helvetica").text(`$${order.Price_Subtotal.toFixed(2)}`, valueX, y);
y += 30; // increased vertical spacing

doc.font("Helvetica-Bold").text(`Tax (${order.Price_Tax_Percentise}%):`, labelX, y, { align: "right", width: valueX - labelX - 10 });
doc.font("Helvetica").text(`$${(order.Price_Subtotal * order.Price_Tax_Percentise / 100).toFixed(2)}`, valueX, y);
y += 30;

doc.font("Helvetica-Bold").text("Shipping:", labelX, y, { align: "right", width: valueX - labelX - 10 });
doc.font("Helvetica").text(`$${order.Shipping_Cost.toFixed(2)}`, valueX, y);
y += 40;

doc.font("Helvetica-Bold").fontSize(13).text("Total:", labelX, y, { align: "right", width: valueX - labelX - 10 });
doc.font("Helvetica").fontSize(13).text(`$${order.Total.toFixed(2)}`, valueX, y);

y += 50; // space after totals



  // Payment Info block - check page break before adding
  const paymentBlockHeight = 70;
  if (y + paymentBlockHeight > maxY) {
    addNewPage();
  }

  doc.fontSize(12).font("Helvetica-Bold").text("Payment Details:", MARGIN, y);
  y += 15;
  doc.fontSize(10).font("Helvetica");
  doc.text(`Cardholder Name: ${order.Payment_CardHolder_Name}`, MARGIN, y);
  y += 15;
  doc.text(`Card Number: ${order.Payment_Card_Number}`, MARGIN, y);
  y += 15;
  doc.text(`Expiry Date: ${order.Payment_Card_Expiry_Date}`, MARGIN, y);

  // Footer - fixed at bottom or on new page if needed
  if (y + 50 > A4_HEIGHT_PT - MARGIN) {
    doc.addPage();
    y = A4_HEIGHT_PT - MARGIN - 50;
  } else {
    y += 50;
  }

  doc.fontSize(10).text("Thank you for your business!", MARGIN, y, { align: "center", width: usableWidth });

  doc.end();
}

module.exports = { generateInvoicePDF };
```

### 6.3. How to Use

To use this function, you would import it into your `server.js` file and create a route that calls it.

```javascript
const express = require('express');
const { generateInvoicePDF } = require('./pdfInvoice');
const orders = require('./data/orders.json');

const app = express();

app.get('/invoice/:transactionId', (req, res) => {
    const transactionId = req.params.transactionId;
    const order = orders.find(o => o.Transaction_Id === transactionId);
    if (order) {
        generateInvoicePDF(order, res);
    } else {
        res.status(404).send('Order not found');
    }
});

app.listen(3000, () => {
    console.log('Server is running on port 3000');
});
```

