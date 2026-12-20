使用py-playwright，包装豆包的脚本

    mkdir doubao-playwright
    cd doubao-playwright/
    python3 -m venv .venv
    source .venv/bin/activate
    
    playwright install
    
    playwright install-deps

playwright codegen  https://www.doubao.com/chat/ --save-storage=auth.json

playwright codegen --load-storage=auth.json  https://www.doubao.com/chat/

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
