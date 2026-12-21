**PR (Pull Request) là một yêu cầu "hãy xem và gộp code của tôi vào branch chính"**. Bạn tạo PR trên website (GitHub), không phải bằng lệnh git thường. Trên GitLab, cùng khái niệm này gọi là **Merge Request (MR)**.

**Vì sao cần PR**

Thay vì push thẳng vào `master`, bạn làm trên một branch riêng, rồi nhờ người khác kiểm tra trước khi gộp:

bash
    git switch -c feature-login        # tạo branch mới# ... sửa code, commit ...
    git push -u origin feature-login   # đẩy branch lên GitHub

Sau đó vào GitHub, thường sẽ thấy nút **Compare & pull request**. Bấm vào, viết tiêu đề và mô tả, rồi **Create pull request**.

**PR gồm những gì**

* Danh sách thay đổi (diff) giữa branch của bạn và `master`.
* Chỗ để người khác **comment, review, yêu cầu sửa**.
* Kết quả kiểm tra tự động (test, build), nếu repo có cấu hình.
* Nút **Merge** để gộp khi mọi thứ ổn.

**Luồng thường gặp**

1. Tạo branch, commit, push.
2. Mở PR.
3. Người khác review, bạn sửa theo góp ý (commit thêm vào cùng branch, PR tự cập nhật).
4. Duyệt xong thì **Merge**, code vào `master`.
5. Xóa branch cũ.

**PR không phải lệnh git**

PR là tính năng của GitHub/GitLab, nằm trên server. Git trên máy bạn chỉ biết branch, commit, push. Vì vậy nó liên quan tới những gì ta đã nói: bạn push branch lên `origin` trước, rồi mới mở PR trên web.

**Khi nào cần PR**

* Làm việc nhóm, cần người khác duyệt code.
* Đóng góp vào dự án của người khác (fork rồi mở PR về repo gốc, đây là cách dùng `upstream` ta nói ở trên).

Nếu bạn làm một mình, không cần PR, push thẳng cũng được.

> Duyệt xong thì Merge, code vào master.

như nào

**Merge** là gộp các commit của branch bạn vào `master`. Bạn làm bằng cách bấm nút trên trang PR, và GitHub tự thực hiện việc gộp trên server.

**Các bước**

1. Mở trang PR trên GitHub.
2. Kéo xuống cuối, bấm nút xanh **Merge pull request**, rồi **Confirm merge**.
3. `master` trên GitHub lúc này đã có code của bạn.
4. Cập nhật máy bạn cho khớp:

bash
    git switch master
    git pull                          # lấy master mới về
    git branch -d feature-login       # xóa branch cũ ở local

GitHub cũng có nút **Delete branch** để xóa branch trên server.

**Ba kiểu merge (bấm mũi tên cạnh nút Merge để chọn)**

| Kiểu                 | Kết quả trong `master`                                              | Khi nào dùng                                     |
| -------------------- | ------------------------------------------------------------------- | ------------------------------------------------ |
| **Merge commit**     | Giữ mọi commit của branch, thêm một commit "Merge pull request #12" | Muốn giữ nguyên lịch sử                          |
| **Squash and merge** | Gộp cả branch thành **một** commit                                  | Branch có nhiều commit lặt vặt, muốn lịch sử gọn |
| **Rebase and merge** | Đặt từng commit của branch lên đầu `master`, không có commit merge  | Muốn lịch sử thẳng một đường                     |

Nếu không chắc thì dùng mặc định (Merge commit), hoặc Squash nếu dự án có quy ước đó.

**Khi nút Merge bị khóa hoặc có cảnh báo**

* **"This branch has conflicts"**: branch bạn và `master` cùng sửa một dòng. Phải giải quyết xung đột (bấm **Resolve conflicts** trên web, hoặc làm ở máy rồi push lại).
* **Chờ review hoặc test**: repo có thể bắt buộc ít nhất một người duyệt, hoặc test tự động phải xanh trước khi được merge.
* **Không có quyền**: chỉ người có quyền ghi vào repo mới bấm được Merge. Nếu bạn đóng góp qua fork, chủ repo sẽ là người bấm.

**Giải quyết xung đột trên máy (nếu cần)**

bash
    git switch feature-login
    git merge master            # kéo master vào branch của bạn# sửa các file bị đánh dấu <<<<<<< ======= >>>>>>>
    git add .
    git commit
    git push                    # PR tự cập nhật, hết xung đột

**Merge cũng làm được không cần PR**

bash
    git switch master
    git merge feature-login
    git push

Kết quả giống nhau về mặt code. PR chỉ thêm bước review và ghi lại lịch sử thảo luận.

> Create pull request.

dùng cmd được ko

Đang kiểm tra cách tạo yêu cầu merge.

**Được, nhưng không phải bằng lệnh `git`.** PR là tính năng của GitHub chứ không phải của Git, nên cần công cụ dòng lệnh của GitHub là **GitHub CLI (`gh`)**. Cài từ cli.github.com hoặc bằng `winget install GitHub.cli`.

**Cài và đăng nhập (làm một lần)**

bash
    gh auth login        # chọn GitHub.com, HTTPS, đăng nhập bằng trình duyệt

**Tạo PR từ cmd**

bash
    git switch -c feature-login
    # ... sửa code, commit ...
    git push -u origin feature-login
    gh pr create --title "Thêm đăng nhập" --body "Mô tả thay đổi"

Lệnh này tạo PR từ branch hiện tại về branch mặc định (`master`/`main`). Dùng `gh pr create` không kèm tham số thì nó hỏi từng bước. Thêm `--base master` nếu muốn chỉ rõ branch đích, hoặc `--fill` để tự lấy tiêu đề và mô tả từ commit.

**Các lệnh liên quan**

bash
    gh pr list                 # xem các PR đang mở
    gh pr view --web           # mở PR trong trình duyệt
    gh pr checks               # xem test tự động đã xanh chưa
    gh pr merge                # merge PR (hỏi chọn kiểu merge)
    gh pr merge --squash       # merge kiểu squash luôn

Vậy cả luồng PR ta nói ở trên đều làm được từ cmd: push branch, `gh pr create`, rồi `gh pr merge`.

**Nếu bạn dùng GitLab (Merge Request)**

Có hai cách:

bash
    # 1. Push option, tạo MR ngay khi push, không cần cài thêm gì
    git push -u origin feature-login -o merge_request.create -o merge_request.target=master
    # 2. GitLab CLI
    glab mr create
    glab mr merge

**Nếu không muốn cài gì**

Chỉ cần `git push -u origin feature-login`. Sau khi push, GitHub và GitLab thường in ra một đường link trong cmd, bạn bấm vào để mở trang tạo PR/MR trên web, như dòng này:
    remote: Create a pull request for 'feature-login' on GitHub by visiting:
    remote:   https://github.com/alice/my-project/pull/new/feature-login

**P/S: nếu tạo PR báo đỏ (conflict) => git fetch origin, git merge origin/master (vào nhánh hiện tại vd "feature", xử lý conflict, xong add, commit, push rồi tạo lại PR).**
