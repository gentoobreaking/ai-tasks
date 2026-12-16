---
id: T001
project: videoapp2
source_project: videoapp2
title: 修正 release.yml 不要追加版本號到 build.gradle.kts
assignee: "OpenCode with nemotron-3.5-super-vl-120b-a12b"
priority: high
type: bugfix
status: done
created: 2026-12-15
updated: 2026-12-15
estimate: 半天
depends_on: []
github_issue: ""
---

## 目標

修正 `.github/workflows/release.yml` 第 89-94 步，避免每次 Release 發布都 `cat >>` 追加 `versionName`/`versionCode` 到 `app/build.gradle.kts`，導致第二次發布時出現重複定義編譯失敗。

## 背景

`release.yml` 第 80-94 行：

```yaml
- name: Set version in gradle.properties
  run: |
    echo "VERSION_NAME=..." >> ./android/gradle.properties
    echo "VERSION_CODE=..." >> ./android/gradle.properties
    echo "MY_GITHUB_TOKEN=..." >> ./android/gradle.properties

- name: Apply version to build config
  run: |
    cat >> ./android/app/build.gradle.kts << 'EOF'
    android.defaultConfig.versionName = project.findProperty("VERSION_NAME") ?: "1.0.0"
    android.defaultConfig.versionCode = (project.findProperty("VERSION_CODE") ?: "1").toInt()
    EOF
```

`app/build.gradle.kts` 第 14-15 行已經支援從 `gradle.properties` / `findProperty` 讀取版本號，第 89-94 步的 `cat >>` 追加動作完全不必要，且每次 release 都會重複追加，造成編譯錯誤。

## 驗收標準

- [ ] 刪除 `release.yml` 「Apply version to build config」步（第 89-94 行）
- [ ] 保留「Set version in gradle.properties」步（寫入 VERSION_NAME/VERSION_CODE 即可，AGP 會自動讀取）
- [ ] 本地執行 `./gradlew :app:assembleRelease`（配合 `keystore.properties`）可正常編譯，不重複定義 versionName/versionCode
- [ ] CI Release 連續發布兩次以上不出現重複定義錯誤

## 產出

- 修改 `.github/workflows/release.yml`
- 確認 `android/app/build.gradle.kts` 未被 `cat >>` 追加重複內容

## 備註

- `gradle.properties` 的 `VERSION_NAME`/`VERSION_CODE` 已被 `app/build.gradle.kts` 第 14-15 行讀取，無需額外修改 build.gradle.kts。
- 優先級 P0：直接影響 Release 能否成功建置。
