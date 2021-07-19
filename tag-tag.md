# `GET` /tag/:tag

* **Description:** Get the comic list of a tag.
* **Request Parameters**:

| Parameter | Type | Description |
| --- | --- | --- |
| tag | `string` | The tag name. |

* **Request Queries**:

| Parameter | Type | Description |
| --- | --- | --- |
| page | `string/integer` | The comic page you want to search. |

* **Response Parameters:**

This parameters table only explain objects in the `data` object. For the parent object response parameters, go to the [Normal API Response](https://www.github.com/LilShieru/Touwa/wiki/Normal-API-Response) page.

The `data` object will be an array that contains all of the comics with these parameters:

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
`GET /tag/63-loli`

This response was done by myself in July 19, 2021 at 6:14 PM (GMT +7).

```json
{
    "success": true,
    "url": "https://hentaivn.tv/the-loai-63-loli.html?page=1",
    "ping": "847ms",
    "data": [{
        "name": "Girls Eleven (Inazuma Eleven)",
        "link": "https://hentaivn.tv/24875-doc-truyen-girls-eleven-inazuma-eleven.html",
        "id": 24875,
        "chapter_status": "Oneshot",
        "tags": [{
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
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Time Stop",
            "link": "https://hentaivn.tv/the-loai-109-time_stop.html",
            "tag": "109-time_stop"
        }],
        "other_names": [],
        "views": 3490
    }, {
        "name": "Em gái bé bỏng kế bên tôi~",
        "link": "https://hentaivn.tv/24872-doc-truyen-em-gai-be-bong-ke-ben-toi-.html",
        "id": 24872,
        "chapter_status": "Chap 1: sếch em gái",
        "tags": [{
            "name": "BDSM",
            "link": "https://hentaivn.tv/the-loai-24-bdsm.html",
            "tag": "24-bdsm"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Che ít",
            "link": "https://hentaivn.tv/the-loai-101-che_it.html",
            "tag": "101-che_it"
        }, {
            "name": "Handjob",
            "link": "https://hentaivn.tv/the-loai-57-handjob.html",
            "tag": "57-handjob"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Siscon",
            "link": "https://hentaivn.tv/the-loai-79-siscon.html",
            "tag": "79-siscon"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }],
        "other_names": [{
            "name": "Tonari ni Kosite kita Kawaii Onnanoko.",
            "link": "https://hentaivn.tv/ten-khac/tonari+ni+kosite+kita+kawaii+onnanoko."
        }],
        "views": 65532
    }, {
        "name": "Right. Let’s Go To The Park!",
        "link": "https://hentaivn.tv/24827-doc-truyen-right-lets-go-to-the-park.html",
        "id": 24827,
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Cunnilingus",
            "link": "https://hentaivn.tv/the-loai-269-cunnilingus.html",
            "tag": "269-cunnilingus"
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
            "name": "Tomboy",
            "link": "https://hentaivn.tv/the-loai-90-tomboy.html",
            "tag": "90-tomboy"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }],
        "other_names": [{
            "name": "Souda Kouen e Ikou",
            "link": "https://hentaivn.tv/ten-khac/souda+kouen+e+ikou"
        }],
        "views": 63990
    }, {
        "name": "Oshama ni Itazura (Kiratto Pri Chan)",
        "link": "https://hentaivn.tv/24788-doc-truyen-oshama-ni-itazura-kiratto-pri-chan.html",
        "id": 24788,
        "chapter_status": "Oneshot [Full Color]",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "DemonGirl",
            "link": "https://hentaivn.tv/the-loai-212-demon-girl.html",
            "tag": "212-demon-girl"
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
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [],
        "views": 64188
    }, {
        "name": "Saimin Choukyou Diary | Hypnosis Training Diary",
        "link": "https://hentaivn.tv/24868-doc-truyen-saimin-choukyou-diary-hypnosis-training-diary.html",
        "id": 24868,
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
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
            "name": "Dark Skin",
            "link": "https://hentaivn.tv/the-loai-40-dark_skin.html",
            "tag": "40-dark_skin"
        }, {
            "name": "Dirty Old Man",
            "link": "https://hentaivn.tv/the-loai-41-dirty_old_man.html",
            "tag": "41-dirty_old_man"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Foxgirls",
            "link": "https://hentaivn.tv/the-loai-259-foxgirl.html",
            "tag": "259-foxgirl"
        }, {
            "name": "Game",
            "link": "https://hentaivn.tv/the-loai-130-game.html",
            "tag": "130-game"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
        }, {
            "name": "HentaiVN",
            "link": "https://hentaivn.tv/the-loai-102-hentaivn.html",
            "tag": "102-hentaivn"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Mind Control",
            "link": "https://hentaivn.tv/the-loai-113-mind_control.html",
            "tag": "113-mind_control"
        }, {
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Sister",
            "link": "https://hentaivn.tv/the-loai-78-sister.html",
            "tag": "78-sister"
        }, {
            "name": "Slave",
            "link": "https://hentaivn.tv/the-loai-82-slave.html",
            "tag": "82-slave"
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
            "name": "催眠調教ダイアリー♥",
            "link": "https://hentaivn.tv/ten-khac/催眠調教ダイアリー♥"
        }],
        "views": 27626
    }, {
        "name": "Cô nàng Succubus nhỏ nhắn Sutora-chan",
        "link": "https://hentaivn.tv/24857-doc-truyen-co-nang-succubus-nho-nhan-sutora-chan.html",
        "id": 24857,
        "chapter_status": "Oneshot + Comitia Bonus",
        "tags": [{
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "DevilGirl",
            "link": "https://hentaivn.tv/the-loai-105-devilgirl.html",
            "tag": "105-devilgirl"
        }, {
            "name": "Femdom",
            "link": "https://hentaivn.tv/the-loai-47-femdom.html",
            "tag": "47-femdom"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "SchoolGirl",
            "link": "https://hentaivn.tv/the-loai-75-schoolgirl.html",
            "tag": "75-schoolgirl"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }, {
            "name": "Twintails",
            "link": "https://hentaivn.tv/the-loai-261-twintails.html",
            "tag": "261-twintails"
        }],
        "other_names": [{
            "name": "Zenbu Kimi no Sei da.",
            "link": "https://hentaivn.tv/ten-khac/zenbu+kimi+no+sei+da."
        }, {
            "name": "全部君のせいだ",
            "link": "https://hentaivn.tv/ten-khac/全部君のせいだ"
        }, {
            "name": "It's All Your Fault.",
            "link": "https://hentaivn.tv/ten-khac/it's+all+your+fault."
        }],
        "views": 81844
    }, {
        "name": "Hatsukoi Ecchi - First love H.",
        "link": "https://hentaivn.tv/24855-doc-truyen-hatsukoi-ecchi-first-love-h-.html",
        "id": 24855,
        "chapter_status": "Một Seri dài tập",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Bondage",
            "link": "https://hentaivn.tv/the-loai-254-bondage.html",
            "tag": "254-bondage"
        }, {
            "name": "Daughter",
            "link": "https://hentaivn.tv/the-loai-262-daughter.html",
            "tag": "262-daughter"
        }, {
            "name": "Drama",
            "link": "https://hentaivn.tv/the-loai-4-drama.html",
            "tag": "4-drama"
        }, {
            "name": "Father",
            "link": "https://hentaivn.tv/the-loai-243-father.html",
            "tag": "243-father"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "Incest",
            "link": "https://hentaivn.tv/the-loai-62-incest.html",
            "tag": "62-incest"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "NTR",
            "link": "https://hentaivn.tv/the-loai-68-ntr.html",
            "tag": "68-ntr"
        }, {
            "name": "Paizuri",
            "link": "https://hentaivn.tv/the-loai-72-paizuri.html",
            "tag": "72-paizuri"
        }, {
            "name": "Pregnant",
            "link": "https://hentaivn.tv/the-loai-73-pregnant.html",
            "tag": "73-pregnant"
        }, {
            "name": "Rape",
            "link": "https://hentaivn.tv/the-loai-98-rape.html",
            "tag": "98-rape"
        }, {
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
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
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }],
        "other_names": [],
        "views": 92070
    }, {
        "name": "Inakax 5! Icha Love Otomari & Asa made Ecchi Hen",
        "link": "https://hentaivn.tv/24846-doc-truyen-inakax-5-icha-love-otomari-asa-made-ecchi-hen.html",
        "id": 24846,
        "chapter_status": "Sửa chương+truyện",
        "tags": [{
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Handjob",
            "link": "https://hentaivn.tv/the-loai-57-handjob.html",
            "tag": "57-handjob"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }],
        "other_names": [{
            "name": "Inakax 5! Icha Love Otomari & Asa made Ecchi Hen",
            "link": "https://hentaivn.tv/ten-khac/inakax+5!+icha+love+otomari+&+asa+made+ecchi+hen"
        }],
        "views": 104689
    }, {
        "name": "Thiên đường ẩn giấu",
        "link": "https://hentaivn.tv/24843-doc-truyen-thien-duong-an-giau.html",
        "id": 24843,
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "Big Boobs",
            "link": "https://hentaivn.tv/the-loai-23-big_boobs.html",
            "tag": "23-big_boobs"
        }, {
            "name": "Bloomers",
            "link": "https://hentaivn.tv/the-loai-27-bloomers.html",
            "tag": "27-bloomers"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
        }, {
            "name": "Group",
            "link": "https://hentaivn.tv/the-loai-53-group.html",
            "tag": "53-group"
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
            "name": "Shota",
            "link": "https://hentaivn.tv/the-loai-77-shota.html",
            "tag": "77-shota"
        }, {
            "name": "Tsundere",
            "link": "https://hentaivn.tv/the-loai-111-tsundere.html",
            "tag": "111-tsundere"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }],
        "other_names": [],
        "views": 94052
    }, {
        "name": "Megumin ni Kareina Shasei o! 2 (Kono Subarashii Sekai ni Syukufuku o!)",
        "link": "https://hentaivn.tv/24840-doc-truyen-megumin-ni-kareina-shasei-o-2-kono-subarashii-sekai-ni-syukufuku-o.html",
        "id": 24840,
        "chapter_status": "One shot",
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
            "name": "Comedy",
            "link": "https://hentaivn.tv/the-loai-36-comedy.html",
            "tag": "36-comedy"
        }, {
            "name": "Drug",
            "link": "https://hentaivn.tv/the-loai-43-drug.html",
            "tag": "43-drug"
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
            "name": "Shota",
            "link": "https://hentaivn.tv/the-loai-77-shota.html",
            "tag": "77-shota"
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
            "name": "Megumin ni Kareina Shasei o! 2",
            "link": "https://hentaivn.tv/ten-khac/megumin+ni+kareina+shasei+o!+2"
        }],
        "views": 52215
    }, {
        "name": "Bé Thỏ Tới Mùa Động Dục!",
        "link": "https://hentaivn.tv/24838-doc-truyen-be-tho-toi-mua-dong-duc.html",
        "id": 24838,
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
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
            "name": "Romance",
            "link": "https://hentaivn.tv/the-loai-117-romance.html",
            "tag": "117-romance"
        }, {
            "name": "Vanilla",
            "link": "https://hentaivn.tv/the-loai-208-vanilla.html",
            "tag": "208-vanilla"
        }],
        "other_names": [{
            "name": "Usagi wa Seiyoku ga Tsuyoirashii desu",
            "link": "https://hentaivn.tv/ten-khac/usagi+wa+seiyoku+ga+tsuyoirashii+desu"
        }],
        "views": 99670
    }, {
        "name": "Đồng hồ bỏ túi 980¥",
        "link": "https://hentaivn.tv/24824-doc-truyen-dong-ho-bo-tui-980¥.html",
        "id": 24824,
        "chapter_status": "Chap2 nhân văn",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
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
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }, {
            "name": "Teacher",
            "link": "https://hentaivn.tv/the-loai-91-teacher.html",
            "tag": "91-teacher"
        }, {
            "name": "Time Stop",
            "link": "https://hentaivn.tv/the-loai-109-time_stop.html",
            "tag": "109-time_stop"
        }],
        "other_names": [{
            "name": "Stopwatch Bousui ¥980",
            "link": "https://hentaivn.tv/ten-khac/stopwatch+bousui+¥980"
        }],
        "views": 104532
    }, {
        "name": "Nơi hoàn hảo (Qualidea Code)",
        "link": "https://hentaivn.tv/24832-doc-truyen-noi-hoan-hao-qualidea-code.html",
        "id": 24832,
        "chapter_status": "1 bắn",
        "tags": [{
            "name": "Có che",
            "link": "https://hentaivn.tv/the-loai-100-co_che.html",
            "tag": "100-co_che"
        }, {
            "name": "Condom",
            "link": "https://hentaivn.tv/the-loai-210-condom.html",
            "tag": "210-condom"
        }, {
            "name": "Doujinshi",
            "link": "https://hentaivn.tv/the-loai-44-doujinshi.html",
            "tag": "44-doujinshi"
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
            "name": "Oneshot",
            "link": "https://hentaivn.tv/the-loai-71-oneshot.html",
            "tag": "71-oneshot"
        }, {
            "name": "Siscon",
            "link": "https://hentaivn.tv/the-loai-79-siscon.html",
            "tag": "79-siscon"
        }, {
            "name": "Sister",
            "link": "https://hentaivn.tv/the-loai-78-sister.html",
            "tag": "78-sister"
        }, {
            "name": "Small Boobs",
            "link": "https://hentaivn.tv/the-loai-84-small_boobs.html",
            "tag": "84-small_boobs"
        }],
        "other_names": [{
            "name": "Utopia (Qualidea Code)",
            "link": "https://hentaivn.tv/ten-khac/utopia+(qualidea+code)"
        }],
        "views": 52341
    }, {
        "name": "Saimin Otaku Houmon ~Nanase Miina No Baai~",
        "link": "https://hentaivn.tv/24819-doc-truyen-saimin-otaku-houmon-nanase-miina-no-baai-.html",
        "id": 24819,
        "chapter_status": "Oneshot",
        "tags": [{
            "name": "Ahegao",
            "link": "https://hentaivn.tv/the-loai-20-ahegao.html",
            "tag": "20-ahegao"
        }, {
            "name": "BBM",
            "link": "https://hentaivn.tv/the-loai-257-bbm.html",
            "tag": "257-bbm"
        }, {
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
            "name": "Catgirls",
            "link": "https://hentaivn.tv/the-loai-39-catgirls.html",
            "tag": "39-catgirls"
        }, {
            "name": "Exhibitionism",
            "link": "https://hentaivn.tv/the-loai-46-exhibitionism.html",
            "tag": "46-exhibitionism"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Mind Control",
            "link": "https://hentaivn.tv/the-loai-113-mind_control.html",
            "tag": "113-mind_control"
        }, {
            "name": "Monster",
            "link": "https://hentaivn.tv/the-loai-66-monster.html",
            "tag": "66-monster"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "NTR",
            "link": "https://hentaivn.tv/the-loai-68-ntr.html",
            "tag": "68-ntr"
        }, {
            "name": "School Uniform",
            "link": "https://hentaivn.tv/the-loai-74-school_uniform.html",
            "tag": "74-school_uniform"
        }, {
            "name": "Stockings",
            "link": "https://hentaivn.tv/the-loai-81-stockings.html",
            "tag": "81-stockings"
        }, {
            "name": "Sweating",
            "link": "https://hentaivn.tv/the-loai-250-sweating.html",
            "tag": "250-sweating"
        }, {
            "name": "Swimsuit",
            "link": "https://hentaivn.tv/the-loai-86-swimsuit.html",
            "tag": "86-swimsuit"
        }, {
            "name": "X-ray",
            "link": "https://hentaivn.tv/the-loai-94-x_ray.html",
            "tag": "94-x_ray"
        }],
        "other_names": [],
        "views": 108503
    }, {
        "name": "Nhật ký của Sakura",
        "link": "https://hentaivn.tv/24821-doc-truyen-nhat-ky-cua-sakura.html",
        "id": 24821,
        "chapter_status": "Chap 1: Tớ thích cậu",
        "tags": [{
            "name": "Big Penis",
            "link": "https://hentaivn.tv/the-loai-32-big_penis.html",
            "tag": "32-big_penis"
        }, {
            "name": "Blackmail",
            "link": "https://hentaivn.tv/the-loai-267-blackmail.html",
            "tag": "267-blackmail"
        }, {
            "name": "BlowJobs",
            "link": "https://hentaivn.tv/the-loai-28-blowjobs.html",
            "tag": "28-blowjobs"
        }, {
            "name": "Brother",
            "link": "https://hentaivn.tv/the-loai-242-brother.html",
            "tag": "242-brother"
        }, {
            "name": "Cheating",
            "link": "https://hentaivn.tv/the-loai-34-cheating.html",
            "tag": "34-cheating"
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
            "name": "Full Color",
            "link": "https://hentaivn.tv/the-loai-37-full_color.html",
            "tag": "37-full_color"
        }, {
            "name": "Glasses",
            "link": "https://hentaivn.tv/the-loai-56-glasses.html",
            "tag": "56-glasses"
        }, {
            "name": "Loli",
            "link": "https://hentaivn.tv/the-loai-63-loli.html",
            "tag": "63-loli"
        }, {
            "name": "Mind Break",
            "link": "https://hentaivn.tv/the-loai-121-mind_break.html",
            "tag": "121-mind_break"
        }, {
            "name": "Nakadashi",
            "link": "https://hentaivn.tv/the-loai-205-nakadashi.html",
            "tag": "205-nakadashi"
        }, {
            "name": "Netori",
            "link": "https://hentaivn.tv/the-loai-1-netori.html",
            "tag": "1-netori"
        }, {
            "name": "NTR",
            "link": "https://hentaivn.tv/the-loai-68-ntr.html",
            "tag": "68-ntr"
        }, {
            "name": "Pregnant",
            "link": "https://hentaivn.tv/the-loai-73-pregnant.html",
            "tag": "73-pregnant"
        }, {
            "name": "Series",
            "link": "https://hentaivn.tv/the-loai-87-series.html",
            "tag": "87-series"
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
            "name": "終わりの日記帳 絶儚フルカラー",
            "link": "https://hentaivn.tv/ten-khac/終わりの日記帳+絶儚フルカラー"
        }],
        "views": 111581
    }]
}
```