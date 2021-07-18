# `GET` /doujin/:name

* **Description:** Get the comic list of a doujinshi.
* **Request Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| name | `string` | The doujinshi name. |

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
`GET /doujin/Love+Live!`

This response was done by myself in July 17, 2021 at 9:33 AM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv/tim-kiem-doujinshi.html?key=Love%2BLive!&page=1",
    "ping": "404ms",
    "data": [{
        "name": "Sonoda Vibration!! (Love Live!)",
        "link": "https://hentaivn.tv/23605-doc-truyen-sonoda-vibration-love-live.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Comedy",
            "link": "https://hentaivn.tv/the-loai-36-comedy.html",
            "tag": "36-comedy"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Non-hen",
            "link": "https://hentaivn.tv/the-loai-201-non_hen.html",
            "tag": "201-non_hen"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }],
        "other_names": [],
        "views": 113667
    }, {
        "name": "Joshidaisei Kosaka Honoka no YariCir Jikenbo (Love Live!)",
        "link": "https://hentaivn.tv/20020-doc-truyen-joshidaisei-kosaka-honoka-no-yaricir-jikenbo-love-live.html",
        "chapter_status": "Lâu lâu trồi lên",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Anal",
            "link": "https://hentaivn.tv/the-loai-21-anal.html",
            "tag": "21-anal"
        }, {
            "name": "Big Ass",
            "link": "https://hentaivn.tv/the-loai-133-big_ass.html",
            "tag": "133-big_ass"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "Double Penetration",
            "link": "https://hentaivn.tv/the-loai-42-double_penetration.html",
            "tag": "42-double_penetration"
        }, {
            "name": "Drug",
            "link": "https://hentaivn.tv/the-loai-43-drug.html",
            "tag": "43-drug"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }],
        "other_names": [{
            "name": "College Girl Honoka Kousaka’s Hookup Club Case Files (Love Live!)",
            "link": "https://hentaivn.tv/ten-khac/college+girl+honoka+kousaka’s+hookup+club+case+files+(love+live!)"
        }],
        "views": 146996
    }, {
        "name": "Stardust Melody",
        "link": "https://hentaivn.tv/19212-doc-truyen-stardust-melody.html",
        "chapter_status": "Thanh tẩy tâm hồn nào",
        "tags": [{
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 36202
    }, {
        "name": "RUBYKAN LOVE Copybon (Love Live! Sunshine!!)",
        "link": "https://hentaivn.tv/18947-doc-truyen-rubykan-love-copybon-love-live-sunshine.html",
        "chapter_status": "Oneshot nhạt",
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
        }],
        "other_names": [{
            "name": "るびぃかん Love コピー本",
            "link": "https://hentaivn.tv/ten-khac/るびぃかん+love+コピー本"
        }],
        "views": 41842
    }, {
        "name": "Bokura no Love Live! 15",
        "link": "https://hentaivn.tv/18554-doc-truyen-bokura-no-love-live-15.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Adult",
            "link": "https://hentaivn.tv/the-loai-116-adult.html",
            "tag": "116-adult"
        }, {
            "name": "Breast Sucking",
            "link": "https://hentaivn.tv/the-loai-33-breast_sucking.html",
            "tag": "33-breast_sucking"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [{
            "name": "僕らのラブライブ! 15",
            "link": "https://hentaivn.tv/ten-khac/僕らのラブライブ!+15"
        }, {
            "name": "Love Step",
            "link": "https://hentaivn.tv/ten-khac/love+step"
        }, {
            "name": "Love Live",
            "link": "https://hentaivn.tv/ten-khac/love+live"
        }],
        "views": 30888
    }, {
        "name": "Idol 100% Naka Live! (Love Live!)",
        "link": "https://hentaivn.tv/17969-doc-truyen-idol-100-naka-live-love-live.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "Harem",
            "link": "https://hentaivn.tv/the-loai-58-harem.html",
            "tag": "58-harem"
        }, {
            "name": "Không che",
            "link": "https://hentaivn.tv/the-loai-99-khong_che.html",
            "tag": "99-khong_che"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [],
        "views": 159281
    }, {
        "name": "Sex to Uso to Yurikago to (Love Live!)",
        "link": "https://hentaivn.tv/17764-doc-truyen-sex-to-uso-to-yurikago-to-love-live.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Kuudere",
            "link": "https://hentaivn.tv/the-loai-265-kuudere.html",
            "tag": "265-kuudere"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Masturbation",
            "link": "https://hentaivn.tv/the-loai-65-tu_suong.html",
            "tag": "65-tu_suong"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [{
            "name": "Sex, Pretend, and Cradle",
            "link": "https://hentaivn.tv/ten-khac/sex,+pretend,+and+cradle"
        }],
        "views": 62341
    }, {
        "name": "Riri's Hypnotic Seduction (Love Live! Sunshine!!)",
        "link": "https://hentaivn.tv/17470-doc-truyen-riris-hypnotic-seduction-love-live-sunshine.html",
        "chapter_status": "Yuri Oneshot",
        "tags": [{
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Cunnilingus",
            "link": "https://hentaivn.tv/the-loai-269-cunnilingus.html",
            "tag": "269-cunnilingus"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Femdom",
            "link": "https://hentaivn.tv/the-loai-47-femdom.html",
            "tag": "47-femdom"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Mind Control",
            "link": "https://hentaivn.tv/the-loai-113-mind_control.html",
            "tag": "113-mind_control"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [{
            "name": "【ASMR】Riri's Hypnotic Seduction",
            "link": "https://hentaivn.tv/ten-khac/【asmr】riri's+hypnotic+seduction"
        }],
        "views": 81161
    }, {
        "name": "Joshidaisei Minami Kotori no YariCir Jikenbo Case.4 (Love Live!)",
        "link": "https://hentaivn.tv/17672-doc-truyen-joshidaisei-minami-kotori-no-yaricir-jikenbo-case-4-love-live.html",
        "chapter_status": "Hàng về",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Anal",
            "link": "https://hentaivn.tv/the-loai-21-anal.html",
            "tag": "21-anal"
        }, {
            "name": "BBM",
            "link": "https://hentaivn.tv/the-loai-257-bbm.html",
            "tag": "257-bbm"
        }, {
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
            "name": "Condom",
            "link": "https://hentaivn.tv/the-loai-210-condom.html",
            "tag": "210-condom"
        }, {
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "Double Penetration",
            "link": "https://hentaivn.tv/the-loai-42-double_penetration.html",
            "tag": "42-double_penetration"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Harem",
            "link": "https://hentaivn.tv/the-loai-58-harem.html",
            "tag": "58-harem"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [{
            "name": "College Girl Kotori Minami's Hookup Circle Files Case.4 (Love Live!)",
            "link": "https://hentaivn.tv/ten-khac/college+girl+kotori+minami's+hookup+circle+files+case.4+(love+live!)"
        }],
        "views": 215494
    }, {
        "name": "Yohane Mokushiroku (Love Live! Sunshine!!)",
        "link": "https://hentaivn.tv/17387-doc-truyen-yohane-mokushiroku-love-live-sunshine.html",
        "chapter_status": "Oneshot",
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
            "name": "Cosplay",
            "link": "https://hentaivn.tv/the-loai-38-cosplay.html",
            "tag": "38-cosplay"
        }, {
            "name": "Double Penetration",
            "link": "https://hentaivn.tv/the-loai-42-double_penetration.html",
            "tag": "42-double_penetration"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }],
        "other_names": [],
        "views": 76851
    }, {
        "name": "Fan Kansha Day ya yo Love ( Live! Sunshine!! )",
        "link": "https://hentaivn.tv/17013-doc-truyen-fan-kansha-day-ya-yo-love-live-sunshine.html",
        "chapter_status": "One Shot",
        "tags": [{
            "name": "Big Ass",
            "link": "https://hentaivn.tv/the-loai-133-big_ass.html",
            "tag": "133-big_ass"
        }, {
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
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "GangBang",
            "link": "https://hentaivn.tv/the-loai-51-gangbang.html",
            "tag": "51-gangbang"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
        }, {
            "name": "Maids",
            "link": "https://hentaivn.tv/the-loai-64-maids.html",
            "tag": "64-maids"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Paizuri",
            "link": "https://hentaivn.tv/the-loai-72-paizuri.html",
            "tag": "72-paizuri"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }],
        "other_names": [{
            "name": "ファン感謝デーやよ (ラブライブ!)",
            "link": "https://hentaivn.tv/ten-khac/ファン感謝デーやよ+(ラブライブ!)"
        }],
        "views": 61605
    }, {
        "name": "Anata ni Torokeru Yohane ( Love Live! Sushine!! )",
        "link": "https://hentaivn.tv/16834-doc-truyen-anata-ni-torokeru-yohane-love-live-sushine.html",
        "chapter_status": "One Shot",
        "tags": [{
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
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Paizuri",
            "link": "https://hentaivn.tv/the-loai-72-paizuri.html",
            "tag": "72-paizuri"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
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
            "name": "あなたにとろけるヨハネ",
            "link": "https://hentaivn.tv/ten-khac/あなたにとろけるヨハネ"
        }],
        "views": 81950
    }, {
        "name": "Maid Live Sunshine! DIAmond Service ( Love Live! Sushine!! )",
        "link": "https://hentaivn.tv/16603-doc-truyen-maid-live-sunshine-diamond-service-love-live-sushine.html",
        "chapter_status": "One Shot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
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
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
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
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }, {
            "name": "Shota",
            "link": "https://hentaivn.tv/the-loai-77-shota.html",
            "tag": "77-shota"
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
            "name": "メイドライブサンシャイン！ダイヤモンドサービス",
            "link": "https://hentaivn.tv/ten-khac/メイドライブサンシャイン！ダイヤモンドサービス"
        }],
        "views": 145335
    }, {
        "name": "Những Chỗ Mềm Mại Của Bé You!?",
        "link": "https://hentaivn.tv/16578-doc-truyen-nhung-cho-mem-mai-cua-be-you.html",
        "chapter_status": "[Full Màu]",
        "tags": [{
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Cosplay",
            "link": "https://hentaivn.tv/the-loai-38-cosplay.html",
            "tag": "38-cosplay"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Masturbation",
            "link": "https://hentaivn.tv/the-loai-65-tu_suong.html",
            "tag": "65-tu_suong"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [{
            "name": "You-chan no Ichiban Yawarakai Tokoro (Love Live! Sunshine!!), 曜ちゃんのいちばん 柔らかいところ (ラブライブ!サンシャイン!!)",
            "link": "https://hentaivn.tv/ten-khac/you-chan+no+ichiban+yawarakai+tokoro+(love+live!+sunshine!!),+曜ちゃんのいちばん+柔らかいところ+(ラブライブ!サンシャイン!!)"
        }],
        "views": 135406
    }, {
        "name": "Da-Maid Yohane no Houshiroku ( Love Live! Sushine!! )",
        "link": "https://hentaivn.tv/16504-doc-truyen-da-maid-yohane-no-houshiroku-love-live-sushine.html",
        "chapter_status": "One Shot",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Devil",
            "link": "https://hentaivn.tv/the-loai-104-devil.html",
            "tag": "104-devil"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Handjob",
            "link": "https://hentaivn.tv/the-loai-57-handjob.html",
            "tag": "57-handjob"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
        }, {
            "name": "Maids",
            "link": "https://hentaivn.tv/the-loai-64-maids.html",
            "tag": "64-maids"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Shota",
            "link": "https://hentaivn.tv/the-loai-77-shota.html",
            "tag": "77-shota"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Virgin",
            "link": "https://hentaivn.tv/the-loai-95-virgin.html",
            "tag": "95-virgin"
        }],
        "other_names": [{
            "name": "堕メイドヨハネの奉仕録",
            "link": "https://hentaivn.tv/ten-khac/堕メイドヨハネの奉仕録"
        }],
        "views": 44851
    }]
}
```