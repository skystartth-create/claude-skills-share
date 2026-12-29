# Bộ skill cho Claude Code

67 skill về dựng video, motion graphics, quảng cáo, marketing và lập trình, gom từ các repo mã nguồn mở. Mình chỉ sưu tầm; công sức thuộc về các tác giả ở bảng **Nguồn**.

## Cài đặt

Cần có [Claude Code](https://claude.com/claude-code) và Git.

**Windows (PowerShell)**

```powershell
git clone --depth 1 https://github.com/skystartth-create/claude-skills-share.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force claude-skills-share\skills\* "$HOME\.claude\skills\"
```

**macOS / Linux**

```bash
git clone --depth 1 https://github.com/skystartth-create/claude-skills-share.git
mkdir -p ~/.claude/skills
cp -R claude-skills-share/skills/* ~/.claude/skills/
```

Mở phiên Claude Code mới rồi gõ `/` để xem danh sách. Nếu máy đã có skill trùng tên, lệnh trên sẽ **ghi đè** skill cũ.

Chỉ cần vài skill thì chép riêng thư mục đó. Các nhóm sau dùng chung file nên phải chép cả nhóm: `hyperframes*`, `media-use`, `reverse-any-video`, `style-sampling`.

## Chọn skill theo việc

| Việc | Skill |
|---|---|
| Cắt talking head, dựng clip ngắn | `ffmpeg-skill`, `cut-silences`, `cut-mistakes`, `short-form-edit` |
| Animation, motion graphics | `bang-motion`, `explainer-video`, `hyperframes`, `gsap-*` |
| Phân tích, dựng lại video mẫu | `reav`, `reverse-any-video`, `style-sampling` |
| Xuất HTML ra MP4 | `seek2mp4` |
| Chạy quảng cáo | `ads`, `ad-creative`, `offers` |
| Marketing, nội dung | `marketing-plan`, `content-strategy`, `social`, `copywriting`, `copy-editing`, `customer-research`, `launch` |
| Thiết kế web | `taste-skill`, `taste-copywriting` |
| Quy trình lập trình | `brainstorming`, `writing-plans`, `systematic-debugging`, `test-driven-development` |
| Trả lời ngắn gọn | `caveman` |

## Công cụ cho các skill video

Cài Node.js 22.12+, Python 3.12 và ffmpeg, rồi chạy phần bạn cần:

```
npm install -g ffmpeg-skill@5.5.2 @playwright/cli
ffmpeg-skill setup speech
npx -y seek2mp4 setup
git clone --depth 1 https://github.com/doorlessai/explainer-video.git ~/.cache/doorlessai/explainer-video
npm --prefix ~/.cache/doorlessai/explainer-video install
```

## Nên biết trước khi cài

- Skill là hướng dẫn và script mà Claude có thể chạy trên máy bạn. Hãy xem qua skill trước khi dùng.
- `taste-skill` có một hook tự chạy script kiểm tra `gate.mjs` khi Claude kết thúc lượt.
- Nhóm `hyperframes` sẽ hỏi trước khi gửi thông tin sử dụng về HyperFrames; bạn có thể từ chối.
- Một số skill dùng dịch vụ bên ngoài, có thể cần tài khoản hoặc trả phí.

## Skill hay khác, cài từ nguồn gốc

- [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft): video sản phẩm bằng Remotion.
- [Remotion](https://www.remotion.dev/docs): có giấy phép riêng, công ty có thể phải trả phí.

## Nguồn

Mỗi skill giữ giấy phép của tác giả gốc. Toàn văn nằm trong thư mục [`licenses/`](licenses/). Repo này không cấp thêm quyền nào.

| Repo gốc | Giấy phép | Skill |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | MIT | `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills` |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Apache-2.0 | `caveman`, `caveman-commit`, `caveman-compress`, `caveman-explore`, `caveman-help`, `caveman-review`, `megacave`, `ultracave`, `investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch`, `verify-and-stop` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | `ad-creative`, `ads`, `content-strategy`, `copy-editing`, `copywriting`, `customer-research`, `launch`, `marketing-plan`, `marketing-psychology`, `offers`, `product-marketing`, `social`, `video` |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | MIT | `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling` |
| [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit) | MIT và giấy phép riêng của kit | `cut-mistakes`, `cut-silences`, `short-form-edit` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT | `taste-skill`, `taste-copywriting` |
| [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) | MIT | `bang-motion` |
| [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | MIT | `explainer-video` |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | MIT | `ffmpeg-skill` |
| [kunchenguid/reav](https://github.com/kunchenguid/reav) | MIT | `reav` |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Apache-2.0 | `playwright-cli` |
| [TongDucThanhNam/seek2mp4](https://github.com/TongDucThanhNam/seek2mp4) | Apache-2.0 | `seek2mp4` |

Đã chỉnh so với bản gốc: đường dẫn script trong `cut-mistakes`, `cut-silences` và `short-form-edit`; phần hướng dẫn chạy của `ffmpeg-skill`. Một vài skill có thể cũ hơn bản mới nhất. Hình ảnh, font và âm thanh đi kèm giữ giấy phép riêng, ghi trong từng thư mục; âm thanh của `media-use` đến từ Pixabay.
