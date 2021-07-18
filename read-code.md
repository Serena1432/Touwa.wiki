# `GET` /read/:code

* **Description:** Get all of the images of a comic with a given code.
* **Request Parameters/Queries**:

| Parameter | Type | Description |
| --- | --- | --- |
| code | `string` | The code given in the `code` parameters of the comic object.<br>It usually looks like `12345-67890-xem-truyen-comic-name-chapter-name`. |

* **Response Parameters:**

This parameters table only explain objects in the `data` object. For the parent object response parameters, go to the [Normal API Response](https://www.github.com/LilShieru/Touwa/wiki/Normal-API-Response) page.

The `data` object will contain these parameters below:

| Name | Type | Description |
| --- | --- | --- |
| comic | `object` | - `comic.name (string)`: The comic name<br>- `comic.link (string)`: The URL leads to the comic page.<br> - `comic.id (integer)`: The comic ID.
| chapter_name | `string` | The comic chapter name. |
| images | `array(string)` | The URL of all the comic chapter images. |

## Example success response
`GET /read/18617-43363-xem-truyen-chuyen-sinh-den-the-gioi-ly-tuong-cua-toi-ch-3-ban-khong-che`

This response was done by myself in July 18, 2021 at 8:32 AM (GMT +7).

```json
{
  "success": true,
  "url": "https://hentaivn.tv/18617-43363-xem-truyen-chuyen-sinh-den-the-gioi-ly-tuong-cua-toi-ch-3-ban-khong-che.html",
  "ping": "318ms",
  "data": {
    "comic": {
      "name": "Chuyển Sinh Đến Thế Giới Lý Tưởng Của Tôi",
      "link": "https://hentaivn.tv/18617-doc-truyen-chuyen-sinh-den-the-gioi-ly-tuong-cua-toi.html",
      "id": 18617
    },
    "chapter_name": "Ch. 3 [Bản Không Che]",
    "images": [
      "https://i3.hentaivn.tv/2021/04/20/1618928674-ba3khngche.jpg?imgmax=1200",
      "https://i2.hentaivn.tv/2020/02/26/1582724131-1581666707-0b.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067060157448192/4.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067071981715526/005.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067081137750016/006.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067091513540608/007.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067098908753920/008.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067105895940136/009.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067117225541703/010.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067123579256842/011.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067132441821204/012.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067140600135751/013.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067148698681394/014.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067160283349052/015.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067169587101788/016.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067174523928666/017.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067181334822993/018.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067187899564092/019.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067197005529118/020.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067201371275304/021.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067206169165864/022.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067213005750272/023.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067220765999145/024.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067228839641158/025.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067237622906940/026.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067246405517402/027.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067256576049232/028.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067267674964018/029.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067275178836008/030.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067286850535434/031.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067290135593050/032.jpg?imgmax=1200",
      "https://cdn.discordapp.com/attachments/829353101352763492/834067304525332540/10000.jpg?imgmax=1200"
    ]
  }
}
```