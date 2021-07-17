# `GET` /comics/latest

* **Description:** Get 10 latest comics from the website.
* **Request Parameters/Queries**: None.
* **Response Parameters:**

This parameters table only explain objects in the `data` object. For the parent object response parameters, go to the [Normal API Response](https://www.github.com/LilShieru/Touwa/wiki/Normal-API-Response) page.

The `data` object will be an array with 10 sub-objects with these parameters in it:

| Name | Type | Description |
| --- | --- | --- |
| name | `string` | The name of the comic. |
| url | `string` | The comic URL. |
| image_url | `string` | The wallpaper image URL. |
| code | `string` | The comic code to be used in the `read` endpoint. |

## Example success response
This response was done by myself in July 17, 2021 at 8:52 PM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv",
    "ping": "712ms",
    "data": [{
        "url": "https://hentaivn.tv/24852-doc-truyen-aishela-va-cay-den-co.html",
        "name": "Aishela Và Cây Đèn Cổ",
        "image_url": "https://t.htvncdn.net/images/190/1626521221-e30c4e4d-a35d-41bf-8a1a-2b0dd9b99a52.jpeg",
        "code": "24852-doc-truyen-aishela-va-cay-den-co"
    }, {
        "url": "https://hentaivn.tv/24794-doc-truyen-mua-cua-duc-vong.html",
        "name": "Mùa của dục vọng",
        "image_url": "https://t.htvncdn.net/images/190/1626519146-01.jpg",
        "code": "24794-doc-truyen-mua-cua-duc-vong"
    }, {
        "url": "https://hentaivn.tv/24851-doc-truyen-riukykappa-my-camgirl-sister.html",
        "name": "(Riukykappa) My camgirl sister",
        "image_url": "https://t.htvncdn.net/images/190/1626516124-29.jpg",
        "code": "24851-doc-truyen-riukykappa-my-camgirl-sister"
    }, {
        "url": "https://hentaivn.tv/24850-doc-truyen-pe-pikachu-may-man.html",
        "name": "Pé Pikachu may mắn",
        "image_url": "https://t.htvncdn.net/images/190/1626508775-1.jpg",
        "code": "24850-doc-truyen-pe-pikachu-may-man"
    }, {
        "url": "https://hentaivn.tv/24849-doc-truyen-teitoku-san-gomennasai-kantai-collectionkancolle-.html",
        "name": "Teitoku-san Gomennasai (Kantai Collection -KanColle-)",
        "image_url": "https://t.htvncdn.net/images/190/1626505636-1.jpg",
        "code": "24849-doc-truyen-teitoku-san-gomennasai-kantai-collectionkancolle-"
    }, {
        "url": "https://hentaivn.tv/24848-doc-truyen-my-mom-is-the-person-i-love.html",
        "name": "My Mom is the Person I love",
        "image_url": "https://t.htvncdn.net/images/190/1626498866-1t.jpg",
        "code": "24848-doc-truyen-my-mom-is-the-person-i-love"
    }, {
        "url": "https://hentaivn.tv/24837-doc-truyen-cuoc-gap-mat-cua-hai-anh-em-va.html",
        "name": "Cuộc gặp mặt của hai anh em và",
        "image_url": "https://t.htvncdn.net/images/190/1626433304-016.jpg",
        "code": "24837-doc-truyen-cuoc-gap-mat-cua-hai-anh-em-va"
    }, {
        "url": "https://hentaivn.tv/24847-doc-truyen-cuong-hiep-shinobu-khi-dang-ngu.html",
        "name": "Cưỡng hiếp Shinobu khi đang ngủ",
        "image_url": "https://t.htvncdn.net/images/190/1626488944-02.jpg",
        "code": "24847-doc-truyen-cuong-hiep-shinobu-khi-dang-ngu"
    }, {
        "url": "https://hentaivn.tv/24846-doc-truyen-inakax-5-icha-love-otomari-asa-made-ecchi-hen.html",
        "name": "Inakax 5! Icha Love Otomari & Asa made Ecchi Hen",
        "image_url": "https://t.htvncdn.net/images/190/1626486598-1.jpg",
        "code": "24846-doc-truyen-inakax-5-icha-love-otomari-asa-made-ecchi-hen"
    }, {
        "url": "https://hentaivn.tv/24845-doc-truyen-when-i-joined-the-club-everyone-but-me-was-an-erotic-rom-cosplayer.html",
        "name": "When I joined the club, everyone but me was an erotic ROM cosplayer",
        "image_url": "https://t.htvncdn.net/images/190/1626461980-cover.jpg",
        "code": "24845-doc-truyen-when-i-joined-the-club-everyone-but-me-was-an-erotic-rom-cosplayer"
    }]
}
```