# `GET` /author/:name

* **Description:** Get the comic list of an author.
* **Request Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| name | `string` | The author name. |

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
`GET /author/Ichiri`

This response was done by myself in July 17, 2021 at 9:11 AM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv/tacgia=Ichiri.html?page=1",
    "ping": "414ms",
    "data": {
        "name": "Ichiri",
        "comics": [{
            "name": "My Ideal Life in Another World Vol. 5",
            "link": "https://hentaivn.tv/24769-doc-truyen-my-ideal-life-in-another-world-vol-5.html",
            "chapter_status": "One shot [hơi dài]",
            "tags": [{
                "name": "Ahegao",
                "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
                "tag": "20-ahegao"
            }, {
                "name": "Catgirls",
                "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
                "tag": "39-catgirls"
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
                "name": "Maids",
                "link": "https://hentaivn.tv/the-loai-64-maids.html",
                "tag": "64-maids"
            }, {
                "name": "Nakadashi",
                "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
                "tag": "205-nakadashi"
            }, {
                "name": "Oneshot",
                "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
                "tag": "71-oneshot"
            }, {
                "name": "Shota",
                "link": "https://hentaivn.tv/the-loai-77-shota.html",
                "tag": "77-shota"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }],
            "other_names": [{
                "name": "Boku no Risou no Isekai Seikatsu 5",
                "link": "https://hentaivn.tv/ten-khac/boku+no+risou+no+isekai+seikatsu+5"
            }],
            "views": 75023
        }, {
            "name": "Chuyển Sinh Đến Thế Giới Lý Tưởng Của Tôi",
            "link": "https://hentaivn.tv/18617-doc-truyen-chuyen-sinh-den-the-gioi-ly-tuong-cua-toi.html",
            "chapter_status": "Chương 3 [Bản Không Che]",
            "tags": [{
                "name": "Ahegao",
                "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
                "tag": "20-ahegao"
            }, {
                "name": "Animal girl",
                "link": "https://hentaivn.tv/the-loai-22-animal_girl.html",
                "tag": "22-animal_girl"
            }, {
                "name": "Big Ass",
                "link": "https://hentaivn.tv/the-loai-133-big_ass.html",
                "tag": "133-big_ass"
            }, {
                "name": "Big Boobs",
                "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
                "tag": "23-big_boobs"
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
                "name": "Catgirls",
                "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
                "tag": "39-catgirls"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Có che",
                "link": "https://hentaivn.tv/the-loai-100-co_che.html",
                "tag": "100-co_che"
            }, {
                "name": "Cunnilingus",
                "link": "https://hentaivn.tv/the-loai-269-cunnilingus.html",
                "tag": "269-cunnilingus"
            }, {
                "name": "Exhibitionism",
                "link": "https://hentaivn.tv/the-loai-46-exhibitionism.html",
                "tag": "46-exhibitionism"
            }, {
                "name": "Foxgirls",
                "link": "https://hentaivn.tv/the-loai-259-foxgirl.html",
                "tag": "259-foxgirl"
            }, {
                "name": "Group",
                "link": "https://hentaivn.tv/the-loai-53-group.html",
                "tag": "53-group"
            }, {
                "name": "Handjob",
                "link": "https://hentaivn.tv/the-loai-57-handjob.html",
                "tag": "57-handjob"
            }, {
                "name": "Harem",
                "link": "https://hentaivn.tv/the-loai-58-harem.html",
                "tag": "58-harem"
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
                "name": "Masturbation",
                "link": "https://hentaivn.tv/the-loai-65-tu_suong.html",
                "tag": "65-tu_suong"
            }, {
                "name": "Nakadashi",
                "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
                "tag": "205-nakadashi"
            }, {
                "name": "School Uniform",
                "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
                "tag": "74-school_uniform"
            }, {
                "name": "Series",
                "link": "https://hentaivn.tv/the-loai-87-series.html",
                "tag": "87-series"
            }, {
                "name": "Shimapan",
                "link": "https://hentaivn.tv/the-loai-246-shimapan.html",
                "tag": "246-shimapan"
            }, {
                "name": "Shota",
                "link": "https://hentaivn.tv/the-loai-77-shota.html",
                "tag": "77-shota"
            }, {
                "name": "Sleeping",
                "link": "https://hentaivn.tv/the-loai-213-sleeping.html",
                "tag": "213-sleeping"
            }, {
                "name": "Small Boobs",
                "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
                "tag": "84-small_boobs"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }, {
                "name": "Swimsuit",
                "link": "https://hentaivn.tv/the-loai-86-swimsuit.html",
                "tag": "86-swimsuit"
            }, {
                "name": "X-ray",
                "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
                "tag": "94-x_ray"
            }],
            "other_names": [{
                "name": "Boku no Risou no Isekai Seikatsu, My Ideal Life In A Different World",
                "link": "https://hentaivn.tv/ten-khac/boku+no+risou+no+isekai+seikatsu,+my+ideal+life+in+a+different+world"
            }],
            "views": 3437735
        }, {
            "name": "Boku niwa Imouto shika Inai (Boku Wa Tomodachi Ga Sukunai)",
            "link": "https://hentaivn.tv/17927-doc-truyen-boku-niwa-imouto-shika-inai-boku-wa-tomodachi-ga-sukunai.html",
            "chapter_status": "Oneshot Full màu + Không che",
            "tags": [{
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
            }, {
                "name": "Group",
                "link": "https://hentaivn.tv/the-loai-53-group.html",
                "tag": "53-group"
            }, {
                "name": "Incest",
                "link": "https://hentaivn.tv/the-loai-62-incest.html",
                "tag": "62-incest"
            }, {
                "name": "Không che",
                "link": "https://hentaivn.tv/the-loai-99-khong_che.html",
                "tag": "99-khong_che"
            }, {
                "name": "Kimono",
                "link": "https://hentaivn.tv/the-loai-110-kimono.html",
                "tag": "110-kimono"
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
                "name": "Sister",
                "link": "https://hentaivn.tv/the-loai-78-sister.html",
                "tag": "78-sister"
            }],
            "other_names": [],
            "views": 87772
        }, {
            "name": "Master, Koyoi mo Yotogi ni Mairimashita (Fate/Grand Order)",
            "link": "https://hentaivn.tv/16893-doc-truyen-master-koyoi-mo-yotogi-ni-mairimashita-fate-grand-order.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Ahegao",
                "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
                "tag": "20-ahegao"
            }, {
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Có che",
                "link": "https://hentaivn.tv/the-loai-100-co_che.html",
                "tag": "100-co_che"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
            }, {
                "name": "Oneshot",
                "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
                "tag": "71-oneshot"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }],
            "other_names": [],
            "views": 82245
        }, {
            "name": "Cuộc sống lí tưởng của tôi tại một thế giới khác",
            "link": "https://hentaivn.tv/16548-doc-truyen-cuoc-song-li-tuong-cua-toi-tai-mot-the-gioi-khac.html",
            "chapter_status": "~Update chap 1 nè",
            "tags": [{
                "name": "Ahegao",
                "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
                "tag": "20-ahegao"
            }, {
                "name": "Animal girl",
                "link": "https://hentaivn.tv/the-loai-22-animal_girl.html",
                "tag": "22-animal_girl"
            }, {
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Catgirls",
                "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
                "tag": "39-catgirls"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Có che",
                "link": "https://hentaivn.tv/the-loai-100-co_che.html",
                "tag": "100-co_che"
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
                "name": "Series",
                "link": "https://hentaivn.tv/the-loai-87-series.html",
                "tag": "87-series"
            }, {
                "name": "Shota",
                "link": "https://hentaivn.tv/the-loai-77-shota.html",
                "tag": "77-shota"
            }, {
                "name": "Small Boobs",
                "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
                "tag": "84-small_boobs"
            }],
            "other_names": [{
                "name": "Boku no Risou no Isekai Seikatsu ",
                "link": "https://hentaivn.tv/ten-khac/boku+no+risou+no+isekai+seikatsu+"
            }, {
                "name": " ボクの理想の異世界生活",
                "link": "https://hentaivn.tv/ten-khac/+ボクの理想の異世界生活"
            }],
            "views": 184126
        }, {
            "name": "Illya to Kuro ga Imouto Nara Shikatanai!! (Fate/kaleid liner Prisma Illya)",
            "link": "https://hentaivn.tv/11369-doc-truyen-illya-to-kuro-ga-imouto-nara-shikatanai-fate-kaleid-liner-prisma-illya.html",
            "chapter_status": "Oneshot (full color)",
            "tags": [{
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Che nhiều",
                "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
                "tag": "129-che_nhieu"
            }, {
                "name": "Có che",
                "link": "https://hentaivn.tv/the-loai-100-co_che.html",
                "tag": "100-co_che"
            }, {
                "name": "Dark Skin",
                "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
                "tag": "40-dark_skin"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
            }, {
                "name": "Imouto",
                "link": "https://hentaivn.tv/the-loai-244-imouto.html",
                "tag": "244-imouto"
            }, {
                "name": "Incest",
                "link": "https://hentaivn.tv/the-loai-62-incest.html",
                "tag": "62-incest"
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
                "name": "Shimapan",
                "link": "https://hentaivn.tv/the-loai-246-shimapan.html",
                "tag": "246-shimapan"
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
            }],
            "other_names": [],
            "views": 69217
        }, {
            "name": "MINICUBE (C3 - Cube x Cursed x Curious)",
            "link": "https://hentaivn.tv/11292-doc-truyen-minicube-c3-cube-x-cursed-x-curious.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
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
                "name": "Oral",
                "link": "https://hentaivn.tv/the-loai-70-oral.html",
                "tag": "70-oral"
            }, {
                "name": "Romance",
                "link": "https://hentaivn.tv/the-loai-117-romance.html",
                "tag": "117-romance"
            }, {
                "name": "SchoolGirl",
                "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
                "tag": "75-schoolgirl"
            }, {
                "name": "Shimapan",
                "link": "https://hentaivn.tv/the-loai-246-shimapan.html",
                "tag": "246-shimapan"
            }, {
                "name": "Small Boobs",
                "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
                "tag": "84-small_boobs"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }],
            "other_names": [],
            "views": 58871
        }, {
            "name": "Bell-kun ga Kawaii kara Shikatanaindayo! (Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka?)",
            "link": "https://hentaivn.tv/10817-doc-truyen-bell-kun-ga-kawaii-kara-shikatanaindayo-dungeon-ni-deai-wo-motomeru-no-wa-machigatteiru-darou-ka.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Big Boobs",
                "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
                "tag": "23-big_boobs"
            }, {
                "name": "Breast Sucking",
                "link": "https://hentaivn.tv/the-loai-33-breast_sucking.html",
                "tag": "33-breast_sucking"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Femdom",
                "link": "https://hentaivn.tv/the-loai-47-femdom.html",
                "tag": "47-femdom"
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
                "name": "Paizuri",
                "link": "https://hentaivn.tv/the-loai-72-paizuri.html",
                "tag": "72-paizuri"
            }, {
                "name": "Romance",
                "link": "https://hentaivn.tv/the-loai-117-romance.html",
                "tag": "117-romance"
            }],
            "other_names": [],
            "views": 109739
        }, {
            "name": "Ryouomoi nara Seibetsu Nante Kankeinai yo ne (Fate Grand Order)",
            "link": "https://hentaivn.tv/9751-doc-truyen-ryouomoi-nara-seibetsu-nante-kankeinai-yo-ne-fate-grand-order.html",
            "chapter_status": "Oneshot [Trap]",
            "tags": [{
                "name": "Anal",
                "link": "https://hentaivn.tv/the-loai-21-anal.html",
                "tag": "21-anal"
            }, {
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Garter Belts",
                "link": "https://hentaivn.tv/the-loai-206-garter_belts.html",
                "tag": "206-garter_belts"
            }, {
                "name": "Oneshot",
                "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
                "tag": "71-oneshot"
            }, {
                "name": "Oral",
                "link": "https://hentaivn.tv/the-loai-70-oral.html",
                "tag": "70-oral"
            }, {
                "name": "Trap",
                "link": "https://hentaivn.tv/the-loai-92-trap.html",
                "tag": "92-trap"
            }, {
                "name": "Yaoi",
                "link": "https://hentaivn.tv/the-loai-96-yaoi.html",
                "tag": "96-yaoi"
            }],
            "other_names": [],
            "views": 63227
        }, {
            "name": "Teitoku no Gohoubi Choudai nano ne (Kantai Collection)",
            "link": "https://hentaivn.tv/8449-doc-truyen-teitoku-no-gohoubi-choudai-nano-ne-kantai-collection.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Big Boobs",
                "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
                "tag": "23-big_boobs"
            }, {
                "name": "BlowJobs",
                "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
                "tag": "28-blowjobs"
            }, {
                "name": "Che nhiều",
                "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
                "tag": "129-che_nhieu"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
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
                "name": "Swimsuit",
                "link": "https://hentaivn.tv/the-loai-86-swimsuit.html",
                "tag": "86-swimsuit"
            }],
            "other_names": [],
            "views": 32359
        }, {
            "name": "Illya ga Imouto nara Shikatanai (Fate kaleid liner Prisma Illya)",
            "link": "https://hentaivn.tv/7337-doc-truyen-illya-ga-imouto-nara-shikatanai-fate-kaleid-liner-prisma-illya.html",
            "chapter_status": "[Màu] Romance..",
            "tags": [{
                "name": "Ahegao",
                "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
                "tag": "20-ahegao"
            }, {
                "name": "Brocon",
                "link": "https://hentaivn.tv/the-loai-31-brocon.html",
                "tag": "31-brocon"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Cousin",
                "link": "https://hentaivn.tv/the-loai-2-cousin.html",
                "tag": "2-cousin"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
            }, {
                "name": "Incest",
                "link": "https://hentaivn.tv/the-loai-62-incest.html",
                "tag": "62-incest"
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
                "name": "School Uniform",
                "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
                "tag": "74-school_uniform"
            }, {
                "name": "SchoolGirl",
                "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
                "tag": "75-schoolgirl"
            }, {
                "name": "Siscon",
                "link": "https://hentaivn.tv/the-loai-79-siscon.html",
                "tag": "79-siscon"
            }, {
                "name": "Small Boobs",
                "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
                "tag": "84-small_boobs"
            }],
            "other_names": [{
                "name": "I Can't Help It If Illya Is My Little Sister!",
                "link": "https://hentaivn.tv/ten-khac/i+can't+help+it+if+illya+is+my+little+sister!"
            }],
            "views": 76132
        }, {
            "name": "ALfheim Offline -Silica Route-",
            "link": "https://hentaivn.tv/5580-doc-truyen-alfheim-offlinesilica-route-.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Catgirls",
                "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
                "tag": "39-catgirls"
            }, {
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Cosplay",
                "link": "https://hentaivn.tv/the-loai-38-cosplay.html",
                "tag": "38-cosplay"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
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
                "name": "Small Boobs",
                "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
                "tag": "84-small_boobs"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }],
            "other_names": [],
            "views": 62957
        }, {
            "name": "Illya To Kuro To Miyu Ga Imouto Nara Shikatanai!!! (Fate Kaleid Liner Prisma Illya)",
            "link": "https://hentaivn.tv/4198-doc-truyen-illya-to-kuro-to-miyu-ga-imouto-nara-shikatanai-fate-kaleid-liner-prisma-illya.html",
            "chapter_status": "Oneshot [Full Color]",
            "tags": [{
                "name": "Có che",
                "link": "https://hentaivn.tv/the-loai-100-co_che.html",
                "tag": "100-co_che"
            }, {
                "name": "Dark Skin",
                "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
                "tag": "40-dark_skin"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
            }, {
                "name": "Full Color",
                "link": "https://hentaivn.tv/the-loai-37-full_color.html",
                "tag": "37-full_color"
            }, {
                "name": "Incest",
                "link": "https://hentaivn.tv/the-loai-62-incest.html",
                "tag": "62-incest"
            }, {
                "name": "Loli",
                "link": "https://hentaivn.tv/the-loai-63-loli.html",
                "tag": "63-loli"
            }, {
                "name": "Oneshot",
                "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
                "tag": "71-oneshot"
            }, {
                "name": "School Uniform",
                "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
                "tag": "74-school_uniform"
            }, {
                "name": "Sister",
                "link": "https://hentaivn.tv/the-loai-78-sister.html",
                "tag": "78-sister"
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }, {
                "name": "Swimsuit",
                "link": "https://hentaivn.tv/the-loai-86-swimsuit.html",
                "tag": "86-swimsuit"
            }],
            "other_names": [{
                "name": "illya-to-kuro-to-miyu-ga-imouto-nara-shikatanai",
                "link": "https://hentaivn.tv/ten-khac/illya-to-kuro-to-miyu-ga-imouto-nara-shikatanai"
            }],
            "views": 90532
        }, {
            "name": "Teitoku...Tenzan Tottekureru (Kantai Collection)",
            "link": "https://hentaivn.tv/1767-doc-truyen-teitoku-tenzan-tottekureru-kantai-collection.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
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
                "name": "Teitoku...Tenzan Tottekureru?",
                "link": "https://hentaivn.tv/ten-khac/teitoku...tenzan+tottekureru?"
            }],
            "views": 28351
        }, {
            "name": "Silica Route (Sword Art Online)",
            "link": "https://hentaivn.tv/1283-doc-truyen-silica-route-sword-art-online.html",
            "chapter_status": "Oneshot",
            "tags": [{
                "name": "Che ít",
                "link": "https://hentaivn.tv/the-loai-101-che_it.html",
                "tag": "101-che_it"
            }, {
                "name": "Doujinshi",
                "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
                "tag": "44-doujinshi"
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
            }, {
                "name": "Stockings",
                "link": "https://hentaivn.tv/the-loai-81-stockings.html",
                "tag": "81-stockings"
            }],
            "other_names": [{
                "name": "Sword Art Offline -Silica Route-",
                "link": "https://hentaivn.tv/ten-khac/sword+art+offline+-silica+route-"
            }],
            "views": 79475
        }]
    }
}
```