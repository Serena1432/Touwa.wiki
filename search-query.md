# `GET` /search/:query

* **Description:** Get the search result from a query.
* **Request Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| query | `string` | The search query. |

* **Request Queries**:

| Parameter | Type | Description |
| --- | --- | --- |
| page | `string/integer` | The comic page you want to search. |

* **Response Parameters:**

This parameters table only explain objects in the `data` object. For the parent object response parameters, go to the [Normal API Response](https://www.github.com/LilShieru/Touwa/wiki/Normal-API-Response) page.

The `data` object will be an array that contains the sub-objects of all the comics with these parameters:

| Name | Type | Description |
| --- | --- | --- |
| name | `string` | The name of the comic. |
| id | `integer` | The comic ID. |
| link | `string` | The URL leads to the comic page. |
| chapter_status | `string` | The chapter status. |
| other_names | `array(object)` | - `other_names.name (string)`: The other name.<br>- `other_names.link (string)`: The URL leads to search page of the other name. |
| tags | `array(object)` | - `tags.name (string)`: The tag name.<br>- `tags.link (string)`: The URL leads to search page of the tag.<br>- `tags.tag (string)`: The code to be used in the `tag` endpoint. |
| views | `integer` | The comic's current views. |

## Example success response
`GET /search/Loli`

This response was done by myself in July 18, 2021 at 4:13 PM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv/tim-kiem-truyen.html?key=Loli&page=1",
    "ping": "424ms",
    "data": [{
        "name": "Loli kyo",
        "link": "https://hentaivn.tv/24649-doc-truyen-loli-kyo.html",
        "chapter_status": "Chap 3: địt em eri",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Dirty Old Man",
            "link": "https://hentaivn.tv/the-loai-41-dirty_old_man.html",
            "tag": "41-dirty_old_man"
        }, {
            "name": "Exhibitionism",
            "link": "https://hentaivn.tv/the-loai-46-exhibitionism.html",
            "tag": "46-exhibitionism"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Old Man",
            "link": "https://hentaivn.tv/the-loai-211-old-man.html",
            "tag": "211-old-man"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }],
        "other_names": [{
            "name": "ロリきょ",
            "link": "https://hentaivn.tv/ten-khac/ロリきょ"
        }],
        "views": 526800
    }, {
        "name": "Những đứa cháu JK đều ngực to như này sao?",
        "link": "https://hentaivn.tv/24736-doc-truyen-nhung-dua-chau-jk-deu-nguc-to-nhu-nay-sao.html",
        "chapter_status": "Update Chap 1",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Incest",
            "link": "https://hentaivn.tv/the-loai-62-incest.html",
            "tag": "62-incest"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Paizuri",
            "link": "https://hentaivn.tv/the-loai-72-paizuri.html",
            "tag": "72-paizuri"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Twintails",
            "link": "https://hentaivn.tv/the-loai-261-twintails.html",
            "tag": "261-twintails"
        }],
        "other_names": [{
            "name": "Loli-gao Kyonyuu JK no Meikko ga Iru Fuuzoku ga Arutte Hontou desu ka",
            "link": "https://hentaivn.tv/ten-khac/loli-gao+kyonyuu+jk+no+meikko+ga+iru+fuuzoku+ga+arutte+hontou+desu+ka"
        }],
        "views": 162233
    }, {
        "name": "Force Fucking a Timid Glasses Wearing Loli With My Big Cock",
        "link": "https://hentaivn.tv/23812-doc-truyen-force-fucking-a-timid-glasses-wearing-loli-with-my-big-cock.html",
        "chapter_status": "Chap 4",
        "tags": [{
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Dirty Old Man",
            "link": "https://hentaivn.tv/the-loai-41-dirty_old_man.html",
            "tag": "41-dirty_old_man"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Incest",
            "link": "https://hentaivn.tv/the-loai-62-incest.html",
            "tag": "62-incest"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Old Man",
            "link": "https://hentaivn.tv/the-loai-211-old-man.html",
            "tag": "211-old-man"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Short Hentai",
            "link": "https://hentaivn.tv/the-loai-118-short_hentai.html",
            "tag": "118-short_hentai"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }, {
            "name": "Twintails",
            "link": "https://hentaivn.tv/the-loai-261-twintails.html",
            "tag": "261-twintails"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [],
        "views": 1108810
    }, {
        "name": "Đụ nát lồn em loli bố đời",
        "link": "https://hentaivn.tv/23948-doc-truyen-du-nat-lon-em-loli-bo-doi.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Footjob",
            "link": "https://hentaivn.tv/the-loai-108-footjob.html",
            "tag": "108-footjob"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Không che",
            "link": "https://hentaivn.tv/the-loai-99-khong_che.html",
            "tag": "99-khong_che"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }],
        "other_names": [{
            "name": "Playing Sexy House",
            "link": "https://hentaivn.tv/ten-khac/playing+sexy+house"
        }],
        "views": 175137
    }, {
        "name": "[Loli] Sennyuu! Boyish",
        "link": "https://hentaivn.tv/6260-doc-truyen-loli-sennyuu-boyish.html",
        "chapter_status": "Update Chap 2 - End",
        "tags": [{
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Tomboy",
            "link": "https://hentaivn.tv/the-loai-90-tomboy.html",
            "tag": "90-tomboy"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [{
            "name": "Infiltration! Boyish",
            "link": "https://hentaivn.tv/ten-khac/infiltration!+boyish"
        }],
        "views": 257807
    }, {
        "name": "POISON LOLITA COMPLEX",
        "link": "https://hentaivn.tv/23956-doc-truyen-poison-lolita-complex.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }],
        "other_names": [],
        "views": 65539
    }, {
        "name": "OKKRdeZIPZIP! (Hololive)",
        "link": "https://hentaivn.tv/23660-doc-truyen-okkrdezipzip-hololive.html",
        "chapter_status": "Vol. 1",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Catgirls",
            "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
            "tag": "39-catgirls"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Deepthroat",
            "link": "https://hentaivn.tv/the-loai-268-deepthroat.html",
            "tag": "268-deepthroat"
        }, {
            "name": "DogGirl",
            "link": "https://hentaivn.tv/the-loai-260-doggirl.html",
            "tag": "260-doggirl"
        }, {
            "name": "Futanari",
            "link": "https://hentaivn.tv/the-loai-50-futanari.html",
            "tag": "50-futanari"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 100280
    }, {
        "name": "Hajimete wa Succubus",
        "link": "https://hentaivn.tv/23304-doc-truyen-hajimete-wa-succubus.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Không che",
            "link": "https://hentaivn.tv/the-loai-99-khong_che.html",
            "tag": "99-khong_che"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Twintails",
            "link": "https://hentaivn.tv/the-loai-261-twintails.html",
            "tag": "261-twintails"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [{
            "name": "Loli đây",
            "link": "https://hentaivn.tv/ten-khac/loli+đây"
        }],
        "views": 128859
    }, {
        "name": "Cô Vợ Elf Loli Đã 2̶0̶9̶ 210 Tuổi",
        "link": "https://hentaivn.tv/19275-doc-truyen-co-vo-elf-loli-da-2̶0̶9̶-210-tuoi.html",
        "chapter_status": "Chap bonus ? [Siu phẩm]",
        "tags": [{
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Cunnilingus",
            "link": "https://hentaivn.tv/the-loai-269-cunnilingus.html",
            "tag": "269-cunnilingus"
        }, {
            "name": "Deepthroat",
            "link": "https://hentaivn.tv/the-loai-268-deepthroat.html",
            "tag": "268-deepthroat"
        }, {
            "name": "Elf",
            "link": "https://hentaivn.tv/the-loai-125-elf.html",
            "tag": "125-elf"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Không che",
            "link": "https://hentaivn.tv/the-loai-99-khong_che.html",
            "tag": "99-khong_che"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [{
            "name": "My Petite Elf Wife Is 209 Years Old",
            "link": "https://hentaivn.tv/ten-khac/my+petite+elf+wife+is+209+years+old"
        }],
        "views": 272280
    }, {
        "name": "Loli Is My Sun",
        "link": "https://hentaivn.tv/23076-doc-truyen-loli-is-my-sun.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }],
        "other_names": [{
            "name": "Loli wa Taiyou ",
            "link": "https://hentaivn.tv/ten-khac/loli+wa+taiyou+"
        }, {
            "name": "ロリは太陽",
            "link": "https://hentaivn.tv/ten-khac/ロリは太陽"
        }],
        "views": 192318
    }, {
        "name": "Xơi em loli trong trang phục cosplay gợi cảm",
        "link": "https://hentaivn.tv/22987-doc-truyen-xoi-em-loli-trong-trang-phuc-cosplay-goi-cam.html",
        "chapter_status": "Chap 1",
        "tags": [{
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Cosplay",
            "link": "https://hentaivn.tv/the-loai-38-cosplay.html",
            "tag": "38-cosplay"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [{
            "name": "CosPako! Shiro-chan no Baai | Cosplay Hump! Shiro-chan's case",
            "link": "https://hentaivn.tv/ten-khac/cospako!+shiro-chan+no+baai+|+cosplay+hump!+shiro-chan's+case"
        }],
        "views": 231085
    }, {
        "name": "Tấm Chiếu Mới - Cô Bạn Thuở Nhỏ Dú To Bị Cướp Đi~",
        "link": "https://hentaivn.tv/22984-doc-truyen-tam-chieu-moi-co-ban-thuo-nho-du-to-bi-cuop-di-.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Breast Sucking",
            "link": "https://hentaivn.tv/the-loai-33-breast_sucking.html",
            "tag": "33-breast_sucking"
        }, {
            "name": "BreastJobs",
            "link": "https://hentaivn.tv/the-loai-248-boob-jobs.html",
            "tag": "248-boob-jobs"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "NTR",
            "link": "https://hentaivn.tv/the-loai-68-ntr.html",
            "tag": "68-ntr"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Osananajimi",
            "link": "https://hentaivn.tv/the-loai-209-osananajimi.html",
            "tag": "209-osananajimi"
        }, {
            "name": "Tomboy",
            "link": "https://hentaivn.tv/the-loai-90-tomboy.html",
            "tag": "90-tomboy"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [{
            "name": "Bakunyuu Loli Osananajimi Netorare-bon",
            "link": "https://hentaivn.tv/ten-khac/bakunyuu+loli+osananajimi+netorare-bon"
        }, {
            "name": "Big Tit Loli Childhood Friend Netorare Book",
            "link": "https://hentaivn.tv/ten-khac/big+tit+loli+childhood+friend+netorare+book"
        }],
        "views": 285635
    }, {
        "name": "Loli Is My Sun",
        "link": "https://hentaivn.tv/22711-doc-truyen-loli-is-my-sun.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }],
        "other_names": [{
            "name": "Loli wa Taiyou",
            "link": "https://hentaivn.tv/ten-khac/loli+wa+taiyou"
        }],
        "views": 203373
    }, {
        "name": "Kuro Loli",
        "link": "https://hentaivn.tv/1108-doc-truyen-kuro-loli.html",
        "chapter_status": "Chap 12 [END]",
        "tags": [{
            "name": "Anal",
            "link": "https://hentaivn.tv/the-loai-21-anal.html",
            "tag": "21-anal"
        }, {
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
            "name": "Bloomers",
            "link": "https://hentaivn.tv/the-loai-27-bloomers.html",
            "tag": "27-bloomers"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Double Penetration",
            "link": "https://hentaivn.tv/the-loai-42-double_penetration.html",
            "tag": "42-double_penetration"
        }, {
            "name": "Footjob",
            "link": "https://hentaivn.tv/the-loai-108-footjob.html",
            "tag": "108-footjob"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Incest",
            "link": "https://hentaivn.tv/the-loai-62-incest.html",
            "tag": "62-incest"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nun",
            "link": "https://hentaivn.tv/the-loai-272-nun.html",
            "tag": "272-nun"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
        }, {
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }, {
            "name": "Sister",
            "link": "https://hentaivn.tv/the-loai-78-sister.html",
            "tag": "78-sister"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Twins",
            "link": "https://hentaivn.tv/the-loai-93-twins.html",
            "tag": "93-twins"
        }, {
            "name": "Yandere",
            "link": "https://hentaivn.tv/the-loai-112-yandere.html",
            "tag": "112-yandere"
        }],
        "other_names": [{
            "name": "Black Lolita Field",
            "link": "https://hentaivn.tv/ten-khac/black+lolita+field"
        }],
        "views": 153900
    }, {
        "name": "Bé Loli Dú Mới Nhú Ngây Thơ Muốn Làm Siêu Sao!",
        "link": "https://hentaivn.tv/22719-doc-truyen-be-loli-du-moi-nhu-ngay-tho-muon-lam-sieu-sao.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "NTR",
            "link": "https://hentaivn.tv/the-loai-68-ntr.html",
            "tag": "68-ntr"
        }, {
            "name": "Old Man",
            "link": "https://hentaivn.tv/the-loai-211-old-man.html",
            "tag": "211-old-man"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [{
            "name": "Idol Debut Shita Osananajimi ga if",
            "link": "https://hentaivn.tv/ten-khac/idol+debut+shita+osananajimi+ga+if"
        }],
        "views": 183554
    }]
}
```