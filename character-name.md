# `GET` /character/:name

* **Description:** Get the comic list of a character.
* **Request Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| name | `string` | The character name. |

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
`GET /character/Nico+Yazawa`

This response was done by myself in July 17, 2021 at 9:26 AM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv/tim-kiem-charater.html?key=Nico%2BYazawa&page=1",
    "ping": "406ms",
    "data": [{
        "name": "Watashi no Kuroi Bara no Hime",
        "link": "https://hentaivn.tv/22812-doc-truyen-watashi-no-kuroi-bara-no-hime.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Breast Sucking",
            "link": "https://hentaivn.tv/the-loai-33-breast_sucking.html",
            "tag": "33-breast_sucking"
        }, {
            "name": "Cunnilingus",
            "link": "https://hentaivn.tv/the-loai-269-cunnilingus.html",
            "tag": "269-cunnilingus"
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
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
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
            "name": "My Black Rose Princess",
            "link": "https://hentaivn.tv/ten-khac/my+black+rose+princess"
        }],
        "views": 37085
    }, {
        "name": "Maki-chan ga Otoire o Gaman suru Ohanashi",
        "link": "https://hentaivn.tv/16329-doc-truyen-maki-chan-ga-otoire-o-gaman-suru-ohanashi.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 34520
    }, {
        "name": "Nico Joku (Love Live!)",
        "link": "https://hentaivn.tv/15925-doc-truyen-nico-joku-love-live.html",
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Cheating",
            "link": "https://hentaivn.tv/the-loai-34-cheating.html",
            "tag": "34-cheating"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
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
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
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
            "name": "Nico Rape",
            "link": "https://hentaivn.tv/ten-khac/nico+rape"
        }, {
            "name": "Địt Nico",
            "link": "https://hentaivn.tv/ten-khac/Địt+nico"
        }],
        "views": 173939
    }, {
        "name": "Kì nghỉ hè của Nico và Maki (Love Live!)",
        "link": "https://hentaivn.tv/14868-doc-truyen-ki-nghi-he-cua-nico-va-maki-love-live.html",
        "chapter_status": "Oneshot (Full-Màu)",
        "tags": [{
            "name": "Anal",
            "link": "https://hentaivn.tv/the-loai-21-anal.html",
            "tag": "21-anal"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Cosplay",
            "link": "https://hentaivn.tv/the-loai-38-cosplay.html",
            "tag": "38-cosplay"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "Harem",
            "link": "https://hentaivn.tv/the-loai-58-harem.html",
            "tag": "58-harem"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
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
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Swimsuit",
            "link": "https://hentaivn.tv/the-loai-86-swimsuit.html",
            "tag": "86-swimsuit"
        }],
        "other_names": [{
            "name": "Niko to Maki no Natsuyasumi | にことまきのなつやすみ",
            "link": "https://hentaivn.tv/ten-khac/niko+to+maki+no+natsuyasumi+|++にことまきのなつやすみ"
        }],
        "views": 231013
    }, {
        "name": "Nico-Live! (Love Live!)",
        "link": "https://hentaivn.tv/13920-doc-truyen-nico-live-love-live.html",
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
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Mind Control",
            "link": "https://hentaivn.tv/the-loai-113-mind_control.html",
            "tag": "113-mind_control"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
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
            "name": "にこ生!",
            "link": "https://hentaivn.tv/ten-khac/にこ生!"
        }],
        "views": 78319
    }, {
        "name": "Heart Throbbing Conversation (Love Live!)",
        "link": "https://hentaivn.tv/13729-doc-truyen-heart-throbbing-conversation-love-live.html",
        "chapter_status": "OneShot",
        "tags": [{
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Comedy",
            "link": "https://hentaivn.tv/the-loai-36-comedy.html",
            "tag": "36-comedy"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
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
            "name": "Heart-Throbbing Conversation",
            "link": "https://hentaivn.tv/ten-khac/heart-throbbing+conversation"
        }],
        "views": 17672
    }, {
        "name": "BABY I LOVE YOU (Love Live!)",
        "link": "https://hentaivn.tv/13616-doc-truyen-baby-i-love-you-love-live.html",
        "chapter_status": "OneShot",
        "tags": [{
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 43427
    }, {
        "name": "Ore Yome Saimin (Love Live!)",
        "link": "https://hentaivn.tv/13012-doc-truyen-ore-yome-saimin-love-live.html",
        "chapter_status": "Update Chap 3",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Bloomers",
            "link": "https://hentaivn.tv/the-loai-27-bloomers.html",
            "tag": "27-bloomers"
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
            "name": "Mind Control",
            "link": "https://hentaivn.tv/the-loai-113-mind_control.html",
            "tag": "113-mind_control"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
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
        }],
        "other_names": [],
        "views": 141811
    }, {
        "name": "Halloween Wonderland (Love Live!)",
        "link": "https://hentaivn.tv/12679-doc-truyen-halloween-wonderland-love-live.html",
        "chapter_status": "One-shot",
        "tags": [{
            "name": "Animal girl",
            "link": "https://hentaivn.tv/the-loai-22-animal_girl.html",
            "tag": "22-animal_girl"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Comedy",
            "link": "https://hentaivn.tv/the-loai-36-comedy.html",
            "tag": "36-comedy"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 49416
    }, {
        "name": "First Live (Love Live!)",
        "link": "https://hentaivn.tv/9280-doc-truyen-first-live-love-live.html",
        "chapter_status": "Oneshot [Re-up]",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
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
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "Harem",
            "link": "https://hentaivn.tv/the-loai-58-harem.html",
            "tag": "58-harem"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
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
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }],
        "other_names": [],
        "views": 92616
    }, {
        "name": "Love White (Love Live!)",
        "link": "https://hentaivn.tv/10108-doc-truyen-love-white-love-live.html",
        "chapter_status": "One shot- [Yuri]",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Idol",
            "link": "https://hentaivn.tv/the-loai-61-idol.html",
            "tag": "61-idol"
        }, {
            "name": "Masturbation",
            "link": "https://hentaivn.tv/the-loai-65-tu_suong.html",
            "tag": "65-tu_suong"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 80335
    }, {
        "name": "NicoMaki Triangle Revenge (Love Live!)",
        "link": "https://hentaivn.tv/9545-doc-truyen-nicomaki-triangle-revenge-love-live.html",
        "chapter_status": "One shot- [Yuri]",
        "tags": [{
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 47315
    }, {
        "name": "NicoMaki Kanshou Party (Love Live!)",
        "link": "https://hentaivn.tv/9072-doc-truyen-nicomaki-kanshou-party-love-live.html",
        "chapter_status": "Oneshot [Yuri]",
        "tags": [{
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 44242
    }, {
        "name": "Endless Love ~Kako Kara no Present~ (Love Live!)",
        "link": "https://hentaivn.tv/9023-doc-truyen-endless-love-kako-kara-no-present-love-live.html",
        "chapter_status": "One shot- [Yuri]",
        "tags": [{
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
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
            "name": "Sex Toys",
            "link": "https://hentaivn.tv/the-loai-88-sex_toys.html",
            "tag": "88-sex_toys"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 47760
    }, {
        "name": "Nico Maki Nyan Nyan Hon (Love Live!)",
        "link": "https://hentaivn.tv/8997-doc-truyen-nico-maki-nyan-nyan-hon-love-live.html",
        "chapter_status": "One shot- [Yuri]",
        "tags": [{
            "name": "Catgirls",
            "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
            "tag": "39-catgirls"
        }, {
            "name": "Che nhiều",
            "link": "https://hentaivn.tv/the-loai-129-che_nhieu.html",
            "tag": "129-che_nhieu"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Fingering",
            "link": "https://hentaivn.tv/the-loai-48-fingering.html",
            "tag": "48-fingering"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Yuri",
            "link": "https://hentaivn.tv/the-loai-97-yuri.html",
            "tag": "97-yuri"
        }],
        "other_names": [],
        "views": 51301
    }]
}
```