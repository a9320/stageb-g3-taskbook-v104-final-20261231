# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，38746 字节，SHA-256 `d0e37e03f0b32e53e89a74c194d800db229504b387e04911a285767d7ef24acb`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 51664 个字符的 base64 串；`base64.b64decode(...)` 后应为 38746 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `20f56b6ef1abae47e0a1d3269b02e01ec651e4d72556393500757250b399f497` | 6000 | `c14cd0fca0dc487026af2d128fcf26a5b738697f974cc1298223bf2f77fb53dd` |
| `part02.txt` | 8000 | `1cf1d43716098e3e19fba2c7d05442db4b390d767dfba03951135b926afffd5b` | 6000 | `4dc9a886b6290f64268bac0812cdcb36d73ed790fd39d8cca5c9ff62cebf2836` |
| `part03.txt` | 8000 | `996cded38344ec1df4b882b4b2dcad2159a7382d3805afefb27a181b1c89035e` | 6000 | `05ba9eba79f85e41f5f5e06dd7d7ff27a9a6d2302ae1fd288d18ca937d932553` |
| `part04.txt` | 8000 | `e2903cbdbc57c71d3d0b170e0ef2b03dd3fe05c7d6f1e4f03e8af9fc4798199a` | 6000 | `90573a931854783a499a5e2eeda38fdda52b69ea4ef73f325b69e9df084b5a8e` |
| `part05.txt` | 8000 | `cc37a93dd8531cd7212b90125a1179ec9478f90d552195994e6e3c76601a51f7` | 6000 | `3da1a02214ef7c07ed27d852170c5fdb04085a2f67beacaa7bfc016a0bee8a70` |
| `part06.txt` | 8000 | `6443087fd649ec1036dce5ed1ae648137043be2e4a29d2afdf407d97d0b311d6` | 6000 | `301a37ca68521d3e8dfb9e4e6fc3a440cdf629f36f51b5fd0e1b2d988e1b1283` |
| `part07.txt` | 3664 | `ab48022851b87d060ef886c2e8559c16f161291a462dbde463365207bb674188` | 2746 | `b32fe5ce2876ffd88c72718837b80533e07297b91162a3466224965ecfce3509` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "20f56b6ef1abae47e0a1d3269b02e01ec651e4d72556393500757250b399f497", "decoded_bytes": 6000, "decoded_sha256": "c14cd0fca0dc487026af2d128fcf26a5b738697f974cc1298223bf2f77fb53dd"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "1cf1d43716098e3e19fba2c7d05442db4b390d767dfba03951135b926afffd5b", "decoded_bytes": 6000, "decoded_sha256": "4dc9a886b6290f64268bac0812cdcb36d73ed790fd39d8cca5c9ff62cebf2836"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "996cded38344ec1df4b882b4b2dcad2159a7382d3805afefb27a181b1c89035e", "decoded_bytes": 6000, "decoded_sha256": "05ba9eba79f85e41f5f5e06dd7d7ff27a9a6d2302ae1fd288d18ca937d932553"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "e2903cbdbc57c71d3d0b170e0ef2b03dd3fe05c7d6f1e4f03e8af9fc4798199a", "decoded_bytes": 6000, "decoded_sha256": "90573a931854783a499a5e2eeda38fdda52b69ea4ef73f325b69e9df084b5a8e"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "cc37a93dd8531cd7212b90125a1179ec9478f90d552195994e6e3c76601a51f7", "decoded_bytes": 6000, "decoded_sha256": "3da1a02214ef7c07ed27d852170c5fdb04085a2f67beacaa7bfc016a0bee8a70"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "6443087fd649ec1036dce5ed1ae648137043be2e4a29d2afdf407d97d0b311d6", "decoded_bytes": 6000, "decoded_sha256": "301a37ca68521d3e8dfb9e4e6fc3a440cdf629f36f51b5fd0e1b2d988e1b1283"}, {"part": "part07.txt", "chars": 3664, "text_sha256": "ab48022851b87d060ef886c2e8559c16f161291a462dbde463365207bb674188", "decoded_bytes": 2746, "decoded_sha256": "b32fe5ce2876ffd88c72718837b80533e07297b91162a3466224965ecfce3509"}]
```

