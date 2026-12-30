# 参考资料

[English](../references.md) | 简体中文

本文列出 [checklist.md](checklist.md) 中条目所依据的来源，核对日期为 2026 年 11 月。来源以平台方、标准组织、政府机构和软件公司发布的文档为主；规范性来源已覆盖的事实，不再列出社区讨论或个人报告。条目正文不引用来源，本文按领域组织，每项说明其支撑的行为，并在末尾列出对应的条目 ID，多数条目可按 ID 找到来源；依据通用规范或平台惯例的条目，见开头两节。

## 通用原则与标准

- [Nielsen Norman Group · 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)：状态可见、用户控制与恢复、识别优于回忆等检查角度。
- [W3C · WCAG 2.2](https://www.w3.org/TR/WCAG22/)、[WCAG2ICT](https://www.w3.org/TR/wcag2ict/)：无障碍要求及其在非 Web 软件中的解释。
- [ISO 9241-110:2020](https://www.iso.org/standard/75258.html)：人机交互的对话原则。
- [Google · Site Reliability Engineering · Reliable Product Launches at Scale](https://sre.google/sre-book/reliable-product-launches/)：发布检查清单的增长控制，新增问题以真实事故为依据。CONTRIBUTING.md 中关于出处的说明参考了这一做法。
- [AWS Builders' Library · Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)：有副作用的操作在重试时不产生重复结果。对应条目：`TASK-05`、`NETWORK-02`。

## 平台指南与质量清单

- [Microsoft · UX checklist for desktop applications](https://learn.microsoft.com/en-us/windows/win32/uxguide/top-violations) 与 [Windows User Experience Interaction Guidelines](https://learn.microsoft.com/en-us/windows/win32/uxguide/)：Windows 桌面界面的逐项检查，覆盖窗口、对话框、控件、键盘、错误与帮助。为 Windows 7 编写，此后未更新。
- [Microsoft · Windows app design](https://learn.microsoft.com/en-us/windows/apps/design/)、[Windows app development best practices](https://learn.microsoft.com/en-us/windows/apps/get-started/best-practices)：当前的 Windows 应用设计与开发实践。
- [Microsoft · Certification requirements for Windows desktop apps](https://learn.microsoft.com/en-us/previous-versions/windows/win32/win_cert/certification-requirements-for-windows-desktop-apps)：已归档的桌面应用认证要求，含安装失败回滚、多用户与关机前保存。对应条目：`INSTALL-01`、`SYSTEM-12`、`MANAGED-02`。
- [Apple · Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)：macOS 的窗口、菜单栏、撤销、拖放、文件管理与通知约定。
- [GNOME · Human Interface Guidelines](https://developer.gnome.org/hig/)、[Integrating with GNOME](https://developer.gnome.org/documentation/guidelines/maintainer/integrating.html)：GNOME 应用的交互约定与桌面集成检查。
- [KDE · Human Interface Guidelines](https://develop.kde.org/hig/)：[Simple by default](https://develop.kde.org/hig/simple_by_default/)、[Powerful when needed](https://develop.kde.org/hig/powerful_when_needed/)、[Communicating status changes](https://develop.kde.org/hig/status_changes/)。
- [Google · Adaptive app quality · Desktop](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/experiences/desktop)：Android 应用在桌面环境下的分层质量要求，附测试编号。
- [华为 · HarmonyOS 应用 UX 体验标准](https://developer.huawei.com/consumer/cn/doc/doccenter-ux-design/ux-guidelines-overview-0000001760867048)：鸿蒙通用、大屏与电脑应用的体验标准，附测试方法与判定标准。
- [日本数字厅 · UI 检查表](https://www.digital.go.jp/resources/standard_guidelines)：输入、错误、识别与说明类的具体检查项。
- [韩国 · KRDS 数字政府设计系统](https://www.krds.go.kr/html/site/outline/outline_04.html)：按必需、推荐、优秀分级的服务模式。

## DISPLAY · 显示与布局

- [Microsoft · High DPI Desktop Application Development on Windows](https://learn.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows)：系统缩放、混合 DPI 与远程桌面引起的 DPI 变化。对应条目：`DISPLAY-01`、`DISPLAY-03`、`DISPLAY-02`。
- [Microsoft · Support snap layouts for desktop apps](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/ui/apply-snap-layout-menu)：自绘标题栏与最小窗口尺寸对贴靠布局的影响。对应条目：`WINDOW-02`、`DISPLAY-04`。
- [Microsoft · Win32 UX Guide · Layout](https://learn.microsoft.com/en-us/windows/win32/uxguide/vis-layout)：窗口变大时显示更多内容，正文设最大宽度。对应条目：`DISPLAY-04`。
- [GNOME HIG · Adaptive Design](https://developer.gnome.org/hig/guidelines/adaptive.html)：窗口尺寸变化时的布局适应。对应条目：`DISPLAY-04`。
- [Microsoft · Win32 UX Guide · Tooltips and Infotips](https://learn.microsoft.com/en-us/windows/win32/uxguide/ctrl-tooltips-and-infotips)：被截断的名称可查看全文。对应条目：`DISPLAY-06`。
- [GitHub · Rendering huge pull requests in the GitHub Copilot app](https://github.blog/engineering/user-experience/rendering-huge-pull-requests-in-the-github-copilot-app/)：内容高度变化时按对象锚定阅读位置。对应条目：`DISPLAY-08`。
- [Krita · Color Management Settings](https://docs.krita.org/en/reference_manual/preferences/color_management_settings.html)：画布色彩空间、显示配置与 HDR 输出的区分。对应条目：`DISPLAY-10`。
- [Typora · Zoom](https://support.typora.io/Zoom/)、[Slack · Adjust your zoom level in Slack](https://slack.com/help/articles/236067467-Adjust-your-zoom-level-in-Slack)：界面缩放在应用内设置，提示面板显示当前比例并可复位。对应条目：`DISPLAY-05`。
- [Microsoft · CalculatePopupWindowPosition](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-calculatepopupwindowposition)：计算弹出窗口的位置，使其在桌面上完整可见。对应条目：`DISPLAY-04`。
- [Microsoft · Text scaling](https://learn.microsoft.com/en-us/windows/apps/develop/input/text-scaling)、[Flutter · settings_plugin.cc](https://github.com/flutter/flutter/blob/e36b37012875b78fd8636d46b2ca68747d3b5800/engine/src/flutter/shell/platform/windows/settings_plugin.cc#L117-L130)：Windows 的文字大小设置独立于显示缩放，DirectWrite 和 GDI 不会自动跟随。对应条目：`DISPLAY-06`。
- [Qt Forum · Windows text size](https://forum.qt.io/post/604360)：Qt Widgets 中只有标题栏和菜单随 Windows 的文字大小设置变大。对应条目：`DISPLAY-06`。
- [Microsoft Learn · ICC profile behavior with Advanced Color](https://learn.microsoft.com/en-us/windows/win32/wcs/advanced-color-icc-profiles)、[ImageGlass · #2385](https://github.com/d2phap/ImageGlass/issues/2385)、[mpv · 62f1494](https://github.com/mpv-player/mpv/commit/62f1494661b362eac02e7d6c2f9173f53c0f278f)：开启自动颜色管理后，显示器配置文件的行为改变，做色彩管理的看图和播放软件因此被限制在 sRGB 或被重复色调映射。对应条目：`DISPLAY-10`。
- [OBS Studio · #7970](https://github.com/obsproject/obs-studio/issues/7970)、[Flameshot · #3151](https://github.com/flameshot-org/flameshot/issues/3151)：开启 HDR 时采集的画面过暗或过亮。对应条目：`DISPLAY-10`。

## TYPO · 字体与文本

- [Apple HIG · Typography](https://developer.apple.com/design/human-interface-guidelines/typography)：系统字体、动态字号与可读性。对应条目：`TYPO-01`、`DISPLAY-06`。
- [Notepad++ · Preferences](https://npp-user-manual.org/docs/preferences/)：按需显示空格、行尾和控制字符；以首行作为未命名标签的名称；锁定标签栏、关闭选中文本的拖动。对应条目：`TYPO-07`、`WINDOW-07`、`INPUT-21`。
- [VS Code · User and workspace settings](https://code.visualstudio.com/docs/configure/settings)：`editor.renderWhitespace`；`@modified` 筛选与单项重置；只在键盘触发时确认关闭；可关闭会话恢复；未命名编辑器以内容作标签。对应条目：`TYPO-07`、`SETTINGS-02`、`INPUT-14`、`WINDOW-06`。
- [Obsidian · Readable line length](https://help.obsidian.md/Editing+and+formatting/Readable+line+length)、[Notion · Customize and style your content](https://www.notion.com/help/customize-and-style-your-content)：限制行宽，或全宽开关。对应条目：`TYPO-04`。
- [VS Code · editorOptions.ts](https://github.com/microsoft/vscode/blob/03c265b1adee71ac88f833e065f7bb956b60550a/src/vs/editor/common/config/editorOptions.ts#L2089)：`editor.fontWeight` 接受 1 至 1000 的数值字重，经 `editor.fontVariations` 对应到可变字体的字重。对应条目：`TYPO-02`。
- [Signal Desktop · #3860](https://github.com/signalapp/Signal-Desktop/issues/3860)、[Claude Code · #91179](https://github.com/anthropics/claude-code/issues/91179)：在对话中复制较长的选中内容时，只得到其中一部分。对应条目：`TYPO-06`。

## A11Y · 无障碍

- [W3C · ARIA Authoring Practices Guide · Patterns](https://www.w3.org/WAI/ARIA/apg/patterns/)、[Developing a Keyboard Interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)：复合控件的键盘模型、单一 Tab 停靠、焦点与选中的区分。对应条目：`A11Y-03`、`A11Y-01`、`INPUT-11`。
- [W3C · Understanding Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)：无障碍名称与可见文字一致。对应条目：`A11Y-03`。
- [W3C · WCAG 2.2 · Three Flashes or Below Threshold](https://www.w3.org/TR/WCAG22/#three-flashes-or-below-threshold)、[Understanding Pause, Stop, Hide](https://w3c.github.io/wcag/understanding/pause-stop-hide.html)：闪烁与持续动态内容的控制。对应条目：`A11Y-10`、`A11Y-07`。
- [Apple · accessibilityDisplayShouldDifferentiateWithoutColor](https://developer.apple.com/documentation/appkit/nsworkspace/accessibilitydisplayshoulddifferentiatewithoutcolor)、[Apple · Flashing lights](https://developer.apple.com/documentation/mediaaccessibility/flashing-lights)：macOS 的"不以颜色区分"和"调暗闪烁灯光"设置。对应条目：`A11Y-06`、`A11Y-10`。
- [Apple HIG · Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)、[GNOME HIG · Accessibility](https://developer.gnome.org/hig/guidelines/accessibility.html)：平台的无障碍要求。
- [Microsoft · Win32 UX Guide · Keyboard](https://learn.microsoft.com/en-us/windows/win32/uxguide/inter-keyboard)：Tab 顺序与初始焦点；非用户发起的窗口不设默认按钮。对应条目：`A11Y-02`、`A11Y-01`、`WINDOW-08`。
- [Microsoft · Accessibility Insights for Windows](https://accessibilityinsights.io/docs/windows/overview/)：UI Automation 语义与 Tab 停靠的检查工具。对应条目：`A11Y-03`、`A11Y-02`。
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/full-list/)、[Microsoft · Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines)：输入替代、设置记忆和动效控制，可迁移到普通应用。对应条目：`A11Y-08`、`A11Y-07`、`INPUT-04`、`A11Y-01`。
- [W3C · Understanding Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)、[Understanding Pointer Cancellation](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html)：不移动指针即可关闭悬停内容；松开时触发，移出目标即取消。对应条目：`A11Y-08`。
- [Microsoft · Windows 键盘快捷键](https://support.microsoft.com/en-us/windows/keyboard-shortcuts-in-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec)、[VS Code · Accessibility](https://code.visualstudio.com/docs/configure/accessibility/accessibility)：F6 在窗口的各区域之间循环。对应条目：`A11Y-01`。
- [Microsoft · Create accessible PDFs](https://support.microsoft.com/en-us/accessibility/office-accessibility/create-accessible-pdfs)、[LibreOffice · PDF/UA export](https://help.libreoffice.org/latest/en-US/text/shared/01/ref_pdf_export_universal_accessibility.html)：导出的文档保留标签、阅读顺序、语言和替代文字。对应条目：`A11Y-03`。
- [W3C · Understanding Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)、[Understanding Sensory Characteristics](https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html)：焦点不被固定内容遮住；说明不只依赖形状、位置、颜色或声音。对应条目：`A11Y-02`、`A11Y-06`。
- [Microsoft · Set up an authenticator app as a two-step verification method](https://support.microsoft.com/en-us/account-billing/set-up-an-authenticator-app-as-a-two-step-verification-method-2db39828-15e1-4614-b825-6e2b524e7c95)：无法扫描二维码时手动输入代码。对应条目：`A11Y-09`。
- [Microsoft · Flashing user interface and the GetCaretBlinkTime function](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/dnacc/flashing-user-interface-and-the-getcaretblinktime-function)：自绘光标遵循系统的闪烁设置。对应条目：`A11Y-07`、`A11Y-02`。
- [W3C · Understanding SC 2.1.4 Character Key Shortcuts](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html)、[WCAG 2.1](https://www.w3.org/TR/2025/REC-WCAG21-20250506/#character-key-shortcuts)：由字符键构成的快捷键可以关闭、重新映射，或只在所属控件获得焦点时生效。对应条目：`A11Y-01`。
- [bama · design-rules.md](https://github.com/daveebbelaar/bama/blob/22dc792ea040a35270c219c669f626594267aa1f/skills/design/mac-design/design-rules.md#L131)：用键盘一次展开树的全部层级。对应条目：`A11Y-01`。
- [swiftui-macos-skill · accessibility.md](https://github.com/kageroumado/swiftui-macos-skill/blob/35dd9e51bc4223be7d7ea98733369e2054bcbd2f/skills/swiftui-macos/references/accessibility.md#L124-L126)：焦点移到新建的对象。对应条目：`A11Y-02`。
- [GitHub Copilot app · #1220](https://github.com/github/app/issues/1220)、[Kiro · #12486](https://github.com/kirodotdev/Kiro/issues/12486)、[Proton · #462](https://github.com/moonbit-community/proton/issues/462)：切换到其他应用再返回后键盘焦点丢失，包括屏幕阅读器运行时。对应条目：`A11Y-02`。
- [W3C · CSS Transitions Level 1](https://www.w3.org/TR/css-transitions-1/)：合计时长不大于 0 时过渡不启动，也不触发 `transitionend`，减少动效后等待该事件的流程停住不动。对应条目：`A11Y-07`。
- [W3C · CSS Color Adjustment Level 1](https://www.w3.org/TR/css-color-adjust-1/)、[Microsoft · Contrast themes](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/high-contrast-themes)、[GitHub Desktop · #22949](https://github.com/desktop/desktop/issues/22949)：强制颜色模式去掉阴影和大部分背景图，只靠它们表示的焦点和选中随之消失。对应条目：`A11Y-05`。
- [Apple · accessibilityDisplayShouldIncreaseContrast](https://developer.apple.com/documentation/appkit/nsworkspace/accessibilitydisplayshouldincreasecontrast)、[XDG Desktop Portal · Settings](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Settings.html)：macOS 和 Linux 向应用提供高对比度和减少动态效果的设置。对应条目：`A11Y-05`、`A11Y-07`。
- [Apple · AXAnimatedImagesEnabled()](https://developer.apple.com/documentation/accessibility/axanimatedimagesenabled())、[Electron · systemPreferences v45.5.0](https://github.com/electron/electron/blob/v45.5.0/docs/api/system-preferences.md)：macOS 14 新增动态图像的系统设置，应用可以读取并遵循。对应条目：`A11Y-07`。

## INPUT · 键盘、鼠标、输入法与剪贴板

- [W3C · UI Events](https://www.w3.org/TR/uievents/)：组合输入期间的按键事件与 `isComposing`。对应条目：`INPUT-06`。
- [Chromium · ui_base_features.cc](https://github.com/chromium/chromium/blob/156.0.8078.159/ui/base/ui_base_features.cc)、[Chromium · wayland_input_method_context.cc](https://github.com/chromium/chromium/blob/156.0.8078.159/ui/ozone/platform/wayland/host/wayland_input_method_context.cc)：Wayland 下默认启用 text-input-v3，可用命令行参数改用 v1。对应条目：`INPUT-06`。
- [VS Code · Keyboard layouts in keybindings](https://code.visualstudio.com/docs/configure/keybindings#keyboard-layouts)：按当前键盘布局显示快捷键。对应条目：`INPUT-26`。
- [Apple HIG · Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards)、[The menu bar](https://developer.apple.com/design/human-interface-guidelines/the-menu-bar)：macOS 标准快捷键与完整菜单栏。对应条目：`INPUT-01`、`INPUT-03`。
- [W3C APG · Dialog (Modal)](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)、[Combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)：嵌套浮层的关闭顺序与候选列表中的 Enter。对应条目：`INPUT-02`。
- [KDE · KActionCollection](https://api.kde.org/kactioncollection.html)：动作、默认快捷键与可配置性的统一管理。对应条目：`INPUT-04`、`INPUT-03`。
- [Microsoft · Shell Clipboard Formats](https://learn.microsoft.com/en-us/windows/win32/shell/clipboard)、[Clipboard Formats](https://learn.microsoft.com/en-us/windows/win32/dataxchg/clipboard-formats)、[Clipboard Operations](https://learn.microsoft.com/en-us/windows/win32/dataxchg/clipboard-operations)：多格式剪贴板、虚拟文件与延迟渲染。对应条目：`INPUT-10`、`INPUT-09`、`PRIVACY-10`。
- [Apple · Supporting Drag and Drop Through File Promises](https://developer.apple.com/documentation/appkit/supporting-drag-and-drop-through-file-promises)：尚未生成本地文件时的拖放。对应条目：`INPUT-09`、`INPUT-13`。
- [Apple HIG · Drag and drop](https://developer.apple.com/design/human-interface-guidelines/drag-and-drop)：移动与复制的规则、拖动中自动滚动、放下后的选择、不可撤销拖放前确认。对应条目：`INPUT-21`、`INPUT-09`。
- [Microsoft · Win32 UX Guide · Mouse and Pointers](https://learn.microsoft.com/en-us/windows/win32/uxguide/inter-mouse)：Esc 取消拖动，点击在松开时生效。对应条目：`INPUT-21`、`A11Y-08`。
- [PatternFly · Bulk selection](https://www.patternfly.org/patterns/bulk-selection/)、[eBay Playbook · Selection](https://playbook.ebay.com/design-system/patterns/selection)、[Adobe · React Aria · Selection](https://react-aria.adobe.com/selection)：跨页选择的计数、范围与清除。对应条目：`INPUT-11`。
- [W3C APG · Checkbox](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/)：混合状态的表示。对应条目：`INPUT-11`。
- [Microsoft · PowerToys PowerRename](https://learn.microsoft.com/en-us/windows/powertoys/powerrename)、[VS Code · Basic Editing](https://code.visualstudio.com/docs/editing/codebasics)：批量重命名与替换前预览新旧差异。对应条目：`INPUT-11`、`DATA-16`。
- [VS Code · User interface](https://code.visualstudio.com/docs/editing/getting-started/userinterface)：预览标签与常驻标签。对应条目：`INPUT-17`。
- [Krita · Tablet Settings](https://docs.krita.org/en/reference_manual/preferences/tablet_settings.html)：压感输入与鼠标事件的区分。对应条目：`INPUT-12`。
- [GNOME HIG · Text fields](https://developer.gnome.org/hig/patterns/controls/text-fields.html)、[KDE HIG · Getting input](https://develop.kde.org/hig/getting_input/)、[Apple HIG · Entering data](https://developer.apple.com/design/human-interface-guidelines/entering-data)：输入约束、就地纠错，以及精确数值的直接输入；即时生效的设置在焦点离开输入框时提交。对应条目：`INPUT-18`、`A11Y-08`、`SETTINGS-03`。
- [W3C · Understanding Accessible Authentication (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)：认证流程接受粘贴和凭据管理器。对应条目：`INPUT-19`。
- [GNOME · Evolution 拼写检查](https://teams.pages.gitlab.gnome.org/Websites/help.gnome.org/evolution/mail-composer-spellcheck.html)：按语言选择词典。对应条目：`INPUT-20`。
- [Slack · Set your Enter key preference](https://slack.com/help/articles/115005523006-Set-your-Enter-key-preference)、[Manage your keyboard layout](https://slack.com/help/articles/115005429666-Manage-your-keyboard-layout)、[飞书 · 使用桌面端快捷键](https://www.feishu.cn/hc/zh-CN/articles/894529368028)：Enter 发送还是换行作为设置项，不在"重置所有快捷键"范围内；只在无法检测键盘布局时出现手动选择项。对应条目：`INPUT-22`、`INPUT-26`。
- [Blender · Keymap preferences](https://docs.blender.org/manual/en/latest/editors/preferences/keymap.html)、[Input preferences](https://docs.blender.org/manual/en/latest/editors/preferences/input.html)：对标同类产品的快捷键方案预设、只导出差异；模拟小键盘与三键鼠标；手写笔接口在 Windows Ink 与 WinTab 之间切换。对应条目：`INPUT-04`、`INPUT-12`。
- [Krita · General Settings](https://docs.krita.org/en/reference_manual/preferences/general_settings.html)：粘贴时选用哪种剪贴板表示，含"每次询问"与需要联网的选项；旧版本文件的字号 DPI 换算。对应条目：`INPUT-10`、`SETTINGS-08`。
- [JetBrains · Appearance](https://www.jetbrains.com/help/idea/settings-appearance.html)：只在按住 Alt 时才允许拖放，避免误移动文件、标签和面板。对应条目：`INPUT-21`。
- [LibreOffice · Security Options and Warnings](https://help.libreoffice.org/latest/en-US/text/shared/optionen/securityoptionsdialog.html)：需按住 Ctrl 单击才跟随超链接。对应条目：`INPUT-07`。
- [Microsoft · Text Services Framework](https://learn.microsoft.com/en-us/windows/win32/tsf/what-is-text-services-framework)、[Apple · Writing Tools](https://developer.apple.com/documentation/appkit/writing-tools)：语音、手写和系统写作工具通过平台文本接口进入文本区；自定义文本视图需要接入。对应条目：`INPUT-06`。
- [Windows Terminal · Interaction](https://learn.microsoft.com/en-us/windows/terminal/customize-settings/interaction)、[iTerm2 · Menu Items](https://iterm2.com/documentation-menu-items.html)：粘贴多行或末尾带换行的内容前给出警告。对应条目：`INPUT-10`。
- [ShareX · #9395](https://github.com/ShareX/ShareX/issues/9395)、[Ardia · #12552](https://github.com/ardia-browser/ardia/issues/12552)：24 位位图粘贴后变为全透明，或只写 PNG 时其他程序取不到图片。对应条目：`INPUT-10`。
- [Blender · Fields](https://docs.blender.org/manual/en/latest/interface/controls/buttons/fields.html)：数值框中的数学表达式与单位。对应条目：`INPUT-18`。
- [Microsoft Teams · Check your spelling in multiple languages](https://support.microsoft.com/en-us/teams/chat/check-your-spelling-in-multiple-languages-in-microsoft-teams)、[LibreOffice · Selecting the Document Language](https://help.libreoffice.org/latest/en-US/text/shared/guide/language_select.html)：校对语言独立于界面语言设置，可细到段落和选中文字。对应条目：`INPUT-20`。
- [Microsoft · Win32 UX Guide · Dialog Boxes](https://learn.microsoft.com/en-us/windows/win32/uxguide/win-dialog-box)：提交按钮用具体的动作命名，而不是"确定"或"是/否"。对应条目：`INPUT-02`。
- [WHATWG · HTML · Popover light dismiss](https://html.spec.whatwg.org/multipage/popover.html)：只有按下和松开落在同一目标上，外部点击才关闭弹出层。对应条目：`INPUT-02`。
- [Microsoft · Access keys](https://learn.microsoft.com/en-us/windows/apps/design/input/access-keys)：访问键在同一范围内不重复，并随界面本地化。对应条目：`INPUT-03`。
- [VS Code · Terminal Advanced](https://code.visualstudio.com/docs/terminal/advanced)：集成终端接收哪些快捷键、哪些由编辑器处理。对应条目：`INPUT-04`。
- [Microsoft · LVN_ENDLABELEDIT](https://learn.microsoft.com/en-us/windows/win32/controls/lvn-endlabeledit)、[Apple · Rename files, folders, and disks on Mac](https://support.apple.com/guide/mac-help/rename-files-folders-and-disks-on-mac-mchlp1144/mac)：就地改名的进入与取消。对应条目：`INPUT-07`。
- [Microsoft · Win32 UX Guide · Text Boxes](https://learn.microsoft.com/en-us/windows/win32/uxguide/ctrl-text-boxes)：输入无效时在文本框失去焦点后提示；只在格式化数据中、输入最后一个字符后自动跳到下一个文本框。对应条目：`INPUT-18`。
- [NIST · SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)、[Microsoft · Password box](https://learn.microsoft.com/en-us/windows/apps/design/controls/password-box)：密码框允许粘贴，并提供显示密码的选项。对应条目：`INPUT-07`、`INPUT-19`。
- [Alfred · Understanding Result Ordering](https://www.alfredapp.com/help/kb/understanding-result-ordering/)、[Raycast · Search Bar](https://manual.raycast.com/search-bar.md)、[Microsoft · PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run)：学习型结果排序、别名，以及重置或关闭学习。对应条目：`INPUT-05`。
- [Microsoft · The End of Personalized Menus](https://learn.microsoft.com/en-us/archive/blogs/jensenh/the-end-of-personalized-menus)：Office 默认不再按使用频率调整菜单的原因。对应条目：`INPUT-05`。
- [Microsoft · Win32 UX Guide · Balloons](https://learn.microsoft.com/en-us/windows/win32/uxguide/ctrl-balloons)：密码框的大写锁定提示，以及影响输入的状态提示。对应条目：`INPUT-19`、`INPUT-23`。
- [VS Code · Release notes 1.96](https://code.visualstudio.com/updates/v1_96)、[Microsoft · Type over text in Word](https://support.microsoft.com/en-us/word/type-over-text-in-word-for-windows)：改写模式的标识与停用 Insert 键。对应条目：`INPUT-23`。
- [Microsoft · Win32 UX Guide · Menus](https://learn.microsoft.com/en-us/windows/win32/uxguide/cmd-menus)：右键菜单不作为命令的唯一入口。对应条目：`INPUT-08`。
- [Electron · Context Menu](https://www.electronjs.org/docs/latest/tutorial/context-menu)：网页内容默认没有右键菜单。对应条目：`INPUT-25`。
- [VS Code · #337675](https://github.com/microsoft/vscode/issues/337675)、[Microsoft Learn · ITextProvider2::GetCaretRange](https://learn.microsoft.com/en-us/windows/win32/api/uiautomationcore/nf-uiautomationcore-itextprovider2-getcaretrange)：选择文字时 Windows 放大镜跳回行首。对应条目：`INPUT-25`。
- [GTK · gtk-enable-primary-paste](https://docs.gtk.org/gtk4/property.Settings.gtk-enable-primary-paste.html)：中键粘贴主选区及其开关。对应条目：`INPUT-25`。
- [Flutter · Issue #99074](https://github.com/flutter/flutter/issues/99074)：桌面文本框不支持主选区。对应条目：`INPUT-25`。
- [Flutter · Issue #145122](https://github.com/flutter/flutter/issues/145122)：macOS 系统文本替换在文本框中不生效。对应条目：`INPUT-25`。
- [Apple · TN2150](https://developer.apple.com/library/archive/technotes/tn2150/_index.html)：自绘密码输入控件开启和解除安全输入。对应条目：`INPUT-19`。
- [Microsoft · Respond to the presence of the touch keyboard](https://learn.microsoft.com/en-us/windows/apps/develop/input/respond-to-the-presence-of-the-touch-keyboard)：触摸键盘出现时保持焦点字段可见。对应条目：`INPUT-12`。
- [VS Code · keyboard.dispatch](https://github.com/microsoft/vscode-docs/blob/80b12e22583ee2562888d4b50883957ba7eb93a9/docs/getstarted/settings.md)：按物理键码而不是字符分派快捷键。对应条目：`INPUT-26`。
- [Figma · Accessibility at Figma](https://help.figma.com/hc/en-us/articles/35063862380311-Accessibility-at-Figma)：在文本框中输入特殊字符时忽略 Figma 快捷键的选项。对应条目：`INPUT-26`。
- [Flutter · #153895](https://github.com/flutter/flutter/issues/153895)：在 macOS 的重音字符面板中按方向键和 Esc 后出现多余字符。对应条目：`INPUT-26`。
- [Apple HIG · Context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus)：键盘快捷键显示在主菜单中，不显示在右键菜单中。对应条目：`INPUT-03`。
- [Audacity · Errors FAQ](https://manual.audacityteam.org/man/faq_errors.html)：不同类型的音轨之间不能粘贴。对应条目：`INPUT-10`。
- [freedesktop · Clipboard Manager](https://www.freedesktop.org/wiki/ClipboardManager/)、[Electron · #54645](https://github.com/electron/electron/issues/54645)：X11 上剪贴板内容要交给剪贴板管理器才能在应用退出后保留，Wayland 下写入可能失败且不报错。对应条目：`INPUT-10`。
- [Electron · app.configureWebAuthn v45.7.0](https://github.com/electron/electron/blob/v45.7.0/docs/api/app.md)、[Atlassian · TRELLO-1899](https://jira.atlassian.com/browse/TRELLO-1899)、[Microsoft Entra · Passkeys from external identity providers](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/sign-in-to-microsoft-apps-with-passkeys-from-external-identity-providers/4556448)：没有平台认证器的内嵌登录视图停在通行密钥验证，改在系统浏览器中登录后解决。对应条目：`INPUT-19`。
- [Microsoft Learn · GetAsyncKeyState](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getasynckeystate)、[PowerToys · #30714](https://github.com/microsoft/PowerToys/issues/30714)：交换鼠标主键后，物理按键与映射后的按键不同。对应条目：`INPUT-12`。

## WINDOW · 窗口

- [Qt · QWindow](https://doc.qt.io/qt-6/qwindow.html)：Wayland 等平台不允许应用设置窗口位置。对应条目：`WINDOW-01`。
- [Apple · applicationShouldTerminateAfterLastWindowClosed](https://developer.apple.com/documentation/appkit/nsapplicationdelegate/applicationshouldterminateafterlastwindowclosed(_:))：最后一个窗口关闭后是否退出。对应条目：`WINDOW-03`。
- [Microsoft · Win32 UX Guide · Window Management](https://learn.microsoft.com/en-us/windows/win32/uxguide/win-window-mgt)、[GNOME HIG · Windows](https://developer.gnome.org/hig/patterns/containers/windows.html)、[Apple HIG · Modality](https://developer.apple.com/design/human-interface-guidelines/modality)：主窗口与从属窗口的关系、文档级模态。对应条目：`WINDOW-04`、`WINDOW-12`。
- [Microsoft · Kernel object namespaces](https://learn.microsoft.com/en-us/windows/win32/termserv/kernel-object-namespaces)、[Apple · LSMultipleInstancesProhibited](https://developer.apple.com/documentation/bundleresources/information-property-list/lsmultipleinstancesprohibited)：单实例在多用户会话中的范围。对应条目：`WINDOW-05`、`MANAGED-02`。
- [Microsoft · Navigation history and backwards navigation](https://learn.microsoft.com/en-us/windows/uwp/layout/navigation-history-and-backwards-navigation)、[JetBrains · Recent files and locations](https://www.jetbrains.com/help/idea/recent-files-and-changes.html)：按访问路径后退与前进。对应条目：`WINDOW-06`。
- [Sublime Text · 更新日志](https://www.sublimetext.com/download)：外部启动请求在加载完成后执行；文件在磁盘上变化后不恢复旧的撤销历史；恢复未保存文件时保留编码。对应条目：`WINDOW-05`、`WINDOW-06`、`DATA-02`。
- [mpv · 手册 · --drag-and-drop](https://mpv.io/manual/stable/#options-drag-and-drop)、[--focus-on](https://mpv.io/manual/stable/#options-focus-on)：外部打开的文件是替换当前还是追加到列表，窗口是否取得焦点。对应条目：`WINDOW-05`、`WINDOW-08`。
- [Raycast · Settings](https://manual.raycast.com/settings)、[Alfred · Appearance](https://www.alfredapp.com/help/appearance/)、[Alfred · Snippets troubleshooting](https://www.alfredapp.com/help/troubleshooting/snippets/)：启动器出现在哪个显示器、是否移到当前 Space；一段时间后回到根搜索；默认不取焦点的面板；报告安全输入锁定，对丢字的目标放慢按键事件。对应条目：`WINDOW-13`、`WINDOW-10`、`SYSTEM-04`。
- [JetBrains · System settings](https://www.jetbrains.com/help/idea/system-settings.html)、[Telegram Desktop · 设置字符串](https://translations.telegram.org/en/tdesktop/settings/)：退出前确认；"按住才退出"与快捷键退出前的警告；"Send with Enter"与"Send with Ctrl+Enter"。对应条目：`INPUT-14`、`INPUT-22`。
- [Audacity · The Audacity IPC server failed to initialize](https://support.audacityteam.org/au3/troubleshooting/error-codes/error-the-audacity-ipc-server-failed-to-initialize)、[Jan · Troubleshooting](https://docs.jan.ai/desktop/troubleshooting)：单实例通道或本机服务端口建立失败时有可见的错误，包括上次残留的进程。对应条目：`WINDOW-05`。
- [Avalonia · Issue #14545](https://github.com/AvaloniaUI/Avalonia/issues/14545)：Alt + 空格无法打开系统窗口菜单。对应条目：`WINDOW-02`。
- [Wayland · xdg-decoration](https://wayland.app/protocols/xdg-decoration-unstable-v1)：合成器可以拒绝提供服务端装饰。对应条目：`WINDOW-02`。
- [Zed · PR #39313](https://github.com/zed-industries/zed/pull/39313)：服务端装饰不可用时回退到客户端装饰。对应条目：`WINDOW-02`。
- [Wayland · xdg-activation](https://wayland.app/protocols/xdg-activation-v1)：用令牌请求激活窗口。对应条目：`WINDOW-08`。
- [Tauri · plugins-workspace PR #3592](https://github.com/tauri-apps/plugins-workspace/pull/3592)：第二个实例转交请求前允许已运行的实例来到前台。对应条目：`WINDOW-08`。
- [GNOME HIG · Tabs](https://developer.gnome.org/hig/patterns/nav/tabs.html)：同名文档以所在文件夹区分。对应条目：`WINDOW-07`、`WINDOW-14`。
- [Tauri · #6310](https://github.com/tauri-apps/tauri/issues/6310)：GNOME 上经全局快捷键或托盘显示的窗口，要先点一下才能输入。对应条目：`WINDOW-08`、`WINDOW-10`。
- [wayland-protocols · xdg-session-management 1.48](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/tree/1.48/staging/xdg-session-management)、[KWin · !7475](https://invent.kde.org/plasma/kwin/-/merge_requests/7475)、[Firefox · Bug 2022183](https://bugzilla.mozilla.org/show_bug.cgi?id=2022183)：Wayland 上窗口状态由合成器恢复，合成器可以只恢复会话的一部分。对应条目：`WINDOW-01`。

## APPEARANCE · 外观

- [W3C APG · Window Splitter](https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/)：分隔条的键盘操作与折叠后的恢复。对应条目：`APPEARANCE-05`。
- [Microsoft · Win32 UX Guide · List Views](https://learn.microsoft.com/en-us/windows/win32/uxguide/ctrl-list-views)、[Semi Design · 表格](https://semi.design/design/zh-CN/show/table)：列选择、列宽调整、固定表头与固定列；列表失去焦点后选中项仍然可见。对应条目：`APPEARANCE-05`、`INPUT-11`。
- [VS Code · Modernizing the VS Code UI](https://code.visualstudio.com/blogs/2026/10/15/modern-ui)：改版后增加布局密度设置，并在过渡期保留经典界面。对应条目：`APPEARANCE-04`、`HELP-08`。
- [Apple HIG · Split views](https://developer.apple.com/design/human-interface-guidelines/split-views)、[Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)、[WinUI · NavigationView](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview)、[Microsoft · 显示或隐藏功能区](https://support.microsoft.com/en-us/office/show-or-hide-the-ribbon-in-office-d946b26e-0c8c-402d-a0f7-c6efa296b527)：为隐藏的窗格提供多种可见的找回方式；窗格开关按钮；隐藏的功能区的找回入口。对应条目：`APPEARANCE-05`。
- [Microsoft · Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)、[AppKit · accessibilityDisplayShouldReduceTransparency](https://developer.apple.com/documentation/appkit/nsworkspace/accessibilitydisplayshouldreducetransparency)：用户关闭透明效果后使用不透明背景。对应条目：`APPEARANCE-03`。
- [VS Code · Custom layout](https://code.visualstudio.com/docs/configure/custom-layout)、[JetBrains · Viewing modes](https://www.jetbrains.com/help/idea/ide-viewing-modes.html)：Zen 模式和免打扰模式隐藏编辑区以外的全部界面。对应条目：`APPEARANCE-08`。
- [Flutter · Platform idioms](https://docs.flutter.dev/ui/adaptive-responsive/idioms)：桌面滚动条与各平台的按钮顺序。对应条目：`APPEARANCE-03`。
- [Apple · Optimizing your widget for accented rendering mode and Liquid Glass](https://developer.apple.com/documentation/widgetkit/optimizing-your-widget-for-accented-rendering-mode-and-liquid-glass)：小组件的染色呈现。对应条目：`APPEARANCE-01`。

## SETTINGS · 设置

- [Qt · QSettings](https://doc.qt.io/qt-6/qsettings.html)、[QStandardPaths](https://doc.qt.io/qt-6/qstandardpaths.html)：配置的原生存储位置。对应条目：`SETTINGS-04`。
- [VS Code · Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync)、[Profiles](https://code.visualstudio.com/docs/configure/profiles)：机器相关设置不随同步覆盖，快捷键按平台同步。对应条目：`SETTINGS-06`。
- [GNOME HIG · Switches](https://developer.gnome.org/hig/patterns/controls/switches.html)：开关显示功能是否已实际生效。对应条目：`SETTINGS-03`。
- [Microsoft · Win32 UX Guide · Confirmations](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-confirm)："不再显示"的适用范围；不为用户没做过的修改询问保存；替换提示并列比较两份文件，可保留两者或对全部套用。对应条目：`SETTINGS-07`、`DATA-01`、`FILE-04`。
- [Everything · Options](https://www.voidtools.com/support/everything/options/)：只显示已修改的设置并逐项重置；便携使用时按计算机和用户区分数据库文件名；搜索与运行历史的保留、清除和过期与停用记录分开；以管理员身份运行时，启动的程序同样提权。对应条目：`SETTINGS-02`、`DATA-09`、`PRIVACY-07`、`INSTALL-13`。
- [mpv · 手册 · --reset-on-next-file](https://mpv.io/manual/stable/#options-reset-on-next-file)、[秀丸エディタ · ファイルタイプ別の設定](https://help.maruo.co.jp/hidemaru/html/280_Support.html)：播放中的调整沿用到下一个文件还是按项重置；按文件类型分别生效的一组设置。对应条目：`SETTINGS-05`。
- [Blender · Defaults](https://docs.blender.org/manual/en/latest/getting_started/configuration/defaults.html)、[Inkscape · FAQ](https://inkscape.org/learn/faq/)：从上一版本导入偏好和扩展；用户自装的扩展、调色板和模板放在用户目录，升级后保留；打开旧文件时 DPI 变化提供转换选择。对应条目：`SETTINGS-08`。
- [LibreOffice · Load/Save General options](https://help.libreoffice.org/latest/en-US/text/shared/optionen/01010200.html)：文档内保存的打印机设置和视图位置，由其他用户打开时默认不生效。对应条目：`SETTINGS-06`。
- [LM Studio · User or Developer](https://lmstudio.ai/docs/app/user-interface/modes)、[Zoom · Changing settings in the Zoom Workplace desktop and mobile app](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060612)：只显示聊天界面的 User 模式与开放全部功能的 Developer 模式；各设置页把少用项收进"Advanced"分组。对应条目：`SETTINGS-01`。
- [VS Code · Settings](https://code.visualstudio.com/docs/configure/settings)：搜索过滤器、高级设置在搜索结果中的显示、复制设置 ID。对应条目：`SETTINGS-02`。
- [Microsoft · Launch the Windows Settings app](https://learn.microsoft.com/en-us/windows/apps/develop/launch/launch-settings-app)：`ms-settings:` 链接直接打开系统设置的某一页。对应条目：`HELP-03`、`SYSTEM-05`。
- [LibreOffice · Options](https://help.libreoffice.org/latest/en-US/text/shared/optionen/01000000.html)："重置"把当前页恢复到打开对话框时的状态，与恢复默认值不同。对应条目：`SETTINGS-07`。
- [Microsoft · Excel compatibility versions](https://support.microsoft.com/en-gb/excel/compatibility-versions)：函数行为随工作簿兼容版本变化。对应条目：`SETTINGS-08`。

## LOCALE · 语言与地区

- [Microsoft · Handling a new era in the Japanese calendar in .NET](https://devblogs.microsoft.com/dotnet/handling-a-new-era-in-the-japanese-calendar-in-net/)：日本改元时的纪年处理。对应条目：`LOCALE-03`。
- [IANA · Time Zone Database](https://www.iana.org/time-zones)：时区规则每年多次因政府修改而更新；应用跟随系统数据或更新自带副本。对应条目：`LOCALE-04`。
- [Unicode · UAX #15 Normalization Forms](https://www.unicode.org/reports/tr15/)、[Syncthing · autoNormalize](https://docs.syncthing.net/advanced/folder-autonormalize.html)：规范等价的编码序列；不同系统之间规范化形式不同的文件名。对应条目：`LOCALE-05`、`FILE-03`。
- [Microsoft · StrCmpLogicalW](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-strcmplogicalw)、[Apple · localizedStandardCompare:](https://developer.apple.com/documentation/foundation/nsstring/localizedstandardcompare(_:))：把数字按数值比较的排序，与文件管理器一致。对应条目：`LOCALE-05`。
- [JetBrains · Search Everywhere](https://www.jetbrains.com/help/idea/searching-everywhere.html)、[VS Code 1.86 发布说明](https://code.visualstudio.com/updates/v1_86)：本地化界面中查找动作和设置；译名旁显示英文原名。对应条目：`LOCALE-05`、`INPUT-05`。
- [Microsoft · LOCALE_IMEASURE](https://learn.microsoft.com/en-us/windows/win32/intl/locale-imeasure)：区域设置中的度量制。对应条目：`LOCALE-03`。
- [Blender · Interface preferences](https://docs.blender.org/manual/en/latest/editors/preferences/interface.html)：界面标签、提示和新建数据的名称分别翻译；语言列表按翻译完成度分组。对应条目：`LOCALE-01`、`LOCALE-02`。
- [W3C Internationalization · Accept-Language used for locale setting](https://www.w3.org/International/questions/qa-site-conneg)：不用国旗代表语言。对应条目：`LOCALE-01`。
- [LibreOffice · Export Text File](https://help.libreoffice.org/latest/en-US/text/shared/00/00000207.html)、[CSV filter parameters](https://help.libreoffice.org/latest/en-US/text/shared/guide/csv_params.html)、[Microsoft · Change formula precision in Excel](https://support.microsoft.com/office/change-formula-recalculation-iteration-or-precision-in-excel-73fc7dac-91cf-4d36-86e8-67124f6bcce4)、[OriginLab · Copy data with maximum precision](https://docs.originlab.com/quick-help/copy-with-full-precision/)：复制和导出时使用显示值还是存储值。对应条目：`LOCALE-07`。
- [GNOME · gnome-control-center zh_CN.po](https://github.com/GNOME/gnome-control-center/blob/2c8b93b4af3e3b8b76a5743789a77e791b786dfa/po/zh_CN.po#L7319-L7322)：译文中未翻译的搜索关键词。对应条目：`LOCALE-02`。
- [LibreOffice · Options › General](https://help.libreoffice.org/latest/en-US/text/shared/optionen/01010600.html)：决定两位数年份如何解释的设置。对应条目：`LOCALE-03`。
- [Apple · How storage capacity is measured on Apple devices](https://support.apple.com/en-us/102119)：存储容量的十进制与二进制单位。对应条目：`LOCALE-03`。
- [VS Code · dialogHandler.ts](https://github.com/microsoft/vscode/blob/c19a3f6b954a41a3e246109e37c139f11149aeab/src/vs/workbench/electron-browser/parts/dialogs/dialogHandler.ts)：复制关于对话框时把相对日期改为绝对日期。对应条目：`LOCALE-04`。
- [LibreOffice · Precision as shown](https://help.libreoffice.org/latest/en-US/text/shared/optionen/01060500.html)：按显示精度改写存储值。对应条目：`LOCALE-07`。
- [Everything · Options](https://www.voidtools.com/support/everything/options/)：文件大小可选 JEDEC、IEC 或公制单位；重命名时不选中扩展名。对应条目：`LOCALE-03`、`FILE-04`。

## DATA · 数据保护、保存与恢复

- [Microsoft · ReplaceFileW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-replacefilew)、[MoveFileExW](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw)：替换保存时保留属性与访问控制，写穿缓存。对应条目：`DATA-06`。
- [SQLite · Atomic Commit](https://sqlite.org/atomiccommit.html)、[Online Backup API](https://www.sqlite.org/backup.html)、[Write-Ahead Logging](https://www.sqlite.org/wal.html)：原子提交、运行中数据库的一致备份、WAL 文件属于数据库状态。对应条目：`DATA-06`、`DATA-05`。
- [Apple HIG · File management](https://developer.apple.com/design/human-interface-guidelines/file-management)：自动保存、版本浏览与未保存标记。对应条目：`DATA-02`、`DATA-01`、`DATA-05`、`WINDOW-07`。
- [Apple HIG · Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)：撤销项写明动作、撤销结果可见。对应条目：`DATA-04`。
- [Syncthing · Understanding Synchronization](https://docs.syncthing.net/users/syncing.html)：文件监听会遗漏事件，需要定期扫描；大小写冲突。对应条目：`DATA-07`、`FILE-03`。
- [Obsidian · Back up your files](https://obsidian.md/help/backup)、[Troubleshoot Obsidian Sync](https://obsidian.md/help/sync/troubleshoot)：同步不是备份；不同文件类型的冲突处理。对应条目：`DATA-05`、`DATA-07`。
- [GIMP · Export File](https://docs.gimp.org/3.0/en/gimp-export-dialog.html)、[LibreOffice Calc · Importing and Exporting CSV](https://help.libreoffice.org/latest/en-US/text/scalc/guide/csv_formula.html)、[1Password · Export your data](https://support.1password.com/export/)：完整工程与交换格式的区别，导出范围的说明。对应条目：`DATA-08`。
- [Zotero · Data directory in cloud storage](https://www.zotero.org/support/kb/data_directory_in_cloud_storage_folder)：数据库放在同步盘中的损坏风险。对应条目：`FILE-05`。
- [Zotero · Why can't Zotero find a linked file?](https://www.zotero.org/support/kb/missing_linked_file)、[Typora · Images](https://support.typora.io/Images/)：外部资源的重新定位，应用内移动资源时更新引用。对应条目：`DATA-11`。
- [Slack · Send and read messages](https://slack.com/help/articles/201457107-Send-and-read-messages)、[Telegram · Drafts](https://telegram.org/blog/drafts)：草稿与定时消息的集中入口，会话列表中的草稿标记。对应条目：`DATA-14`、`TASK-17`。
- [Zotero · General preferences](https://www.zotero.org/support/preferences/general)、[Joplin · Attachments](https://joplinapp.org/help/apps/attachments/)：导入时是否附加标签可选；不再被任何笔记引用的附件在笔记历史保留期过后清理；回收站中的条目默认在 30 天后自动清除。对应条目：`DATA-18`、`DATA-15`、`FILE-04`。
- [JetBrains · Invalidate caches](https://www.jetbrains.com/help/idea/invalidate-caches.html)、[Thunderbird · Rebuilding the Global Database](https://support.mozilla.org/en-US/kb/rebuilding-global-database)：从界面重建派生索引，不改动原始数据。对应条目：`DATA-15`、`HELP-07`。
- [FreeFileSync · Variable drive letters](https://freefilesync.org/manual.php?topic=variable-drive-letters)、[Microsoft Learn · Naming a volume](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-volume)：按卷而不是盘符识别备份目标。对应条目：`DATA-19`。
- [Apple · isExcludedFromBackupKey](https://developer.apple.com/documentation/foundation/urlresourcekey/isexcludedfrombackupkey)、[Cache Directory Tagging Specification](https://bford.info/cachedir/)、[container · #404](https://github.com/apple/container/issues/404)：把缓存排除在系统备份之外。对应条目：`DATA-15`。
- [Bandizip · 如何通过安全备份来防止数据损坏](https://cn.bandisoft.com/bandizip/help/backup/)：删除源文件前先测试压缩文件。对应条目：`DATA-06`、`TASK-16`。
- [CLaunch · その他](https://pyonky.github.io/CLaunch-Help/ja/optOther.htm)：便携到 U 盘使用的单用户模式，以相对路径登记项目。对应条目：`DATA-09`。
- [Microsoft · Save a copy before editing](https://support.microsoft.com/en-us/office/collab-files/save-a-copy-before-editing-to-prevent-changing-the-original-file)：自动保存写回原件时，编辑前转到副本。对应条目：`DATA-02`。
- [Microsoft · Data import and analysis options in Excel](https://support.microsoft.com/en-us/excel/data-import-and-analysis-options-in-excel)、[LibreOffice · Text Import](https://help.libreoffice.org/latest/en-US/text/shared/00/00000208.html)：导入时控制类型转换，包括前导零、长数字、日期和解释所用的地区。对应条目：`DATA-18`。
- [Microsoft · File format and extension mismatch in Excel](https://support.microsoft.com/en-us/excel/a-file-is-in-a-different-format-than-its-extension-indicates-in-excel)：扩展名与实际格式不符时给出提示。对应条目：`DATA-18`。
- [Mozilla · Update Infrastructure](https://firefox-source-docs.mozilla.org/update-infrastructure/index.html)、[Tauri · SQL plugin](https://v2.tauri.app/plugin/sql/)：分阶段迁移所用的过渡版本，以及可安全重跑的迁移。对应条目：`DATA-10`。
- [LibreOffice · Security Advisories](https://www.libreoffice.org/security/)：CVE-2020-12801：恢复的加密文档再次保存时失去加密。对应条目：`DATA-02`。
- [Microsoft · Skype is retiring](https://support.microsoft.com/en-us/skype/skype-is-retiring-in-may-2025-what-you-need-to-know)、[Export or delete Skype data](https://support.microsoft.com/en-us/skype/how-do-i-export-or-delete-my-skype-data)：服务退役时的迁移提示与导出范围。对应条目：`DATA-08`。
- [KeePassXC · FAQ](https://keepassxc.org/docs/)、[User Guide](https://keepassxc.org/docs/KeePassXC_UserGuide)、[Cryptomator · Password and Recovery Key](https://docs.cryptomator.org/desktop/password-and-recovery-key/)、[Vault Recovery](https://docs.cryptomator.org/desktop/vault-recovery/)、[Security Target](https://docs.cryptomator.org/security/security-target/)：密钥文件与恢复密钥、改口令的保护范围、附件的临时副本与不加密的元数据。对应条目：`DATA-17`。
- [Bitwarden · Export vault data](https://bitwarden.com/help/export-your-data/)、[1Password · Export your data](https://support.1password.com/export/)、[VeraCrypt · Data Leaks](https://veracrypt.io/en/Data%20Leaks.html)：只能导回原账号的加密导出、明文导出，以及加密卷之外的明文痕迹。对应条目：`DATA-17`。
- [Obsidian · Internal links](https://obsidian.md/help/links)：重命名文件时自动更新内部链接，也可改为提示。对应条目：`DATA-11`。
- [Git · git-push](https://git-scm.com/docs/git-push)：`--force-with-lease` 只在远端仍是预期值时覆盖。对应条目：`DATA-19`。
- [Blender · Recovering lost work](https://docs.blender.org/manual/en/latest/troubleshooting/recover.html)：临时目录中的自动保存文件可能在重启或磁盘清理时被删除。对应条目：`DATA-02`。
- [腾讯云 IM · ConvSetDraft](https://comm.qq.com/im/doc/unity/zh/api/ConvApi/ConvSetDraft.html)：草稿只存在本机，不跨设备同步。对应条目：`DATA-14`。
- [Affinity Photo · Preferences](https://affinity.help/photo2/en-US.lproj/pages/Workspace/preferences.html)：默认不在保存时覆盖导入的 PSD 文件。对应条目：`DATA-18`。
- [OWASP · CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)：被电子表格当作公式执行的字段。对应条目：`DATA-18`。
- [Notepad++ · Preferences › Backup](https://npp-user-manual.org/docs/preferences/#backup)：自定义备份目录中，不同目录的同名文件共用一份备份。对应条目：`DATA-05`。
- [Krita · General Settings](https://docs.krita.org/en/reference_manual/preferences/general_settings.html)：放在临时目录中的自动保存文件可能被系统删除；用 Zip64 保存的文件旧版本打不开。对应条目：`DATA-02`、`INSTALL-05`。
- [Zotero · 7.0 changelog](https://www.zotero.org/support/7.0_changelog)、[Slack Engineering · Reducing Slack's memory footprint](https://slack.engineering/reducing-slacks-memory-footprint/)：大型数据库启动缓慢的修复；不常访问的工作区换用轻量客户端。对应条目：`DATA-12`。
- [Microsoft · Clipboard in Windows](https://support.microsoft.com/en-us/windows/clipboard-in-windows-c436501e-985d-1c8d-97ea-fe46ddf338c6)、[Ditto · Options.cpp](https://github.com/sabrogden/Ditto/blob/a80fd3536bc407cac8cce43b5682022282ace983/src/Options.cpp)：按数量或期限保留历史，固定项除外。对应条目：`DATA-12`、`DATA-19`。

## FILE · 文件与资源

- [Apple · Accessing files from the macOS App Sandbox](https://developer.apple.com/documentation/security/accessing-files-from-the-macos-app-sandbox)：沙箱下的持久授权与安全作用域书签。对应条目：`FILE-01`。
- [ZapFast · #1754](https://github.com/crmne/zapfast/issues/1754)、[Sawhorse · #31](https://github.com/sawhorse3d/sawhorse/issues/31)、[Wordcraft · #6867](https://github.com/storytold/wordcraft/issues/6867)：保存的文件缺少扩展名，或扩展名与所选类型不符。对应条目：`FILE-01`。
- [XDG Desktop Portal · Documents](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Documents.html)、[org.chromium.Chromium · #233](https://github.com/flathub/org.chromium.Chromium/issues/233)：沙箱中保存文件时只授权一个文件名。对应条目：`FILE-01`。
- [Microsoft · Build a Cloud Sync Engine that Supports Placeholder Files](https://learn.microsoft.com/en-us/windows/win32/cfapi/build-a-cloud-file-sync-engine)：仅联机的占位文件。对应条目：`FILE-05`。
- [KDE HIG · Simple by default](https://develop.kde.org/hig/simple_by_default/)：不经打开对话框的文件同样进入最近文件；撤销提示期间推迟不可逆删除。对应条目：`FILE-02`、`INPUT-14`、`DATA-04`。
- [Microsoft Learn · RemoveAllDestinations](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationdestinations-removealldestinations)、[AppendCategory](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-icustomdestinationlist-appendcategory)：清除跳转列表时固定的项保留，用户移除的项不能重新加入。对应条目：`FILE-02`。
- [OBS · Standard Recording Output Guide](https://obsproject.com/kb/standard-recording-output-guide)：录制文件名模板，含来源与时间变量。对应条目：`FILE-03`。
- [Syncthing · FAQ](https://docs.syncthing.net/users/faq.html)、[Joplin · FAQ](https://joplinapp.org/help/faq/)：目录标记缺失时停止同步而不传播删除；把 WebDAV 地址改到空目录后笔记丢失。对应条目：`FILE-05`。
- [JetBrains · Read-only files](https://www.jetbrains.com/help/idea/read-only-files.html)：状态栏显示只读状态，并列出无法解除只读的原因。对应条目：`FILE-08`。
- [Notepad++ · #3020](https://github.com/notepad-plus-plus/notepad-plus-plus/issues/3020)、[FileExplorer · #75](https://github.com/conaticus/FileExplorer/issues/75)、[Microsoft Learn · DBT_DEVICEQUERYREMOVE](https://learn.microsoft.com/en-us/windows/win32/devio/dbt-devicequeryremove)、[Apple · willUnmountNotification](https://developer.apple.com/documentation/appkit/nsworkspace/willunmountnotification)：应用占用可移动介质，使其无法弹出。对应条目：`FILE-08`。
- [mpv · 手册 · --autocreate-playlist](https://mpv.io/manual/stable/#options-autocreate-playlist)、[IrfanView · Browsing properties](https://www.irfanview.net/help/guida/hlp_propertiesx_others_1.htm)：浏览同目录的相邻文件、按类型过滤、到达目录首尾时的行为、删除后跳到下一个文件。对应条目：`FILE-09`。
- [Microsoft · Taskbar](https://learn.microsoft.com/en-us/windows/win32/uxguide/winenv-taskbar)：清除最近项目时一并清除跳转列表。对应条目：`FILE-02`。
- [Bandizip · 如何解决无法自动检测代码页](https://cn.bandisoft.com/bandizip/help/codepage-autodetect-problem/)：压缩包中文件名编码的自动检测可能出错。对应条目：`FILE-03`。
- [The Unarchiver · TUEncodingPopUp.m](https://github.com/mietek/theunarchiver/blob/c6d90c1846bc057c579260b3b2e0112d0cd5a8de/The%20Unarchiver/TUEncodingPopUp.m#L93-L104)：编码菜单逐项显示按该编码解出的文件名。对应条目：`FILE-03`。

## TASK · 任务、响应与资源

- [Microsoft · Win32 UX Guide · Progress Bars](https://learn.microsoft.com/en-us/windows/win32/uxguide/progress-bars)、[GNOME HIG · Progress bars](https://developer.gnome.org/hig/patterns/feedback/progress-bars.html)：总进度、剩余时间、取消与停止的区别。对应条目：`TASK-02`、`TASK-03`。
- [JetBrains · Experimental zero-latency typing](https://blog.jetbrains.com/idea/2015/08/experimental-zero-latency-typing-in-intellij-idea-15-eap/)：输入到显示的延迟。对应条目：`TASK-07`。
- [Microsoft Edge · Performance features](https://support.microsoft.com/en-us/edge/learn-about-performance-features-in-microsoft-edge)：后台节流对播放和采集等活动的例外；节能程序跟随系统节电模式。对应条目：`TASK-08`、`TASK-19`。
- [OBS · Hybrid MP4 / MOV](https://obsproject.com/kb/hybrid-mp4)：录制中断后主体内容与附属信息的可恢复范围。对应条目：`TASK-12`。
- [VS Code · 1.102 更新说明](https://code.visualstudio.com/updates/v1_102)：窗口失焦且需要确认时在 Dock 显示徽标。对应条目：`TASK-06`、`SYSTEM-07`。
- [Obsidian · Settings](https://obsidian.md/help/settings)、[Help and support](https://obsidian.md/help/resources)：启动慢于预期时提示，启动耗时分项可复制，从设置重建库缓存。对应条目：`TASK-01`、`DATA-15`。
- [qBittorrent · Explanation of Options](https://github.com/qbittorrent/qBittorrent/wiki/Explanation-of-Options-in-qBittorrent)：按设定间隔保存续传数据；完成后运行外部程序；添加对话框是否带到前台；任务进行时阻止睡眠；全部连接绑定到指定网卡和 IP。对应条目：`TASK-04`、`TASK-16`、`SYSTEM-08`、`NETWORK-05`。
- [OBS · GPU Selection Guide](https://obsproject.com/kb/gpu-selection-guide)、[Blender · System preferences](https://docs.blender.org/manual/en/latest/editors/preferences/system.html)：多 GPU 时应用使用哪块 GPU；"Allow Online Access"总开关；注册与注销文件关联。对应条目：`TASK-19`、`PRIVACY-04`、`SYSTEM-05`。
- [Affinity Photo 2 · Preferences](https://affinity.help/photo2/English.lproj/pages/Workspace/preferences.html)：内存占用上限与磁盘占用预警；手写笔输入方式；粘贴时优先矢量；渲染器选择；重置字体缓存。对应条目：`TASK-13`、`INPUT-12`、`INPUT-10`、`TASK-19`。
- [Mozilla · Bug 42194](https://bugzilla.mozilla.org/show_bug.cgi?id=42194)：多次点击"发送"导致邮件发送两次。对应条目：`TASK-05`。
- [2BrightSparks · Notify me of missed tasks](https://help.2brightsparks.com/support/solutions/articles/43000336003-notify-me-of-missed-tasks-schedules-)：补跑错过的计划及其副作用。对应条目：`TASK-17`。
- [Microsoft · GDI Objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/gdi-objects)、[User Objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/user-objects)、[Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)：每个进程的 GDI 和 USER 对象配额；工作集反映的内容。对应条目：`TASK-18`。
- [PowerToys #43352](https://github.com/microsoft/PowerToys/issues/43352)及[修复提交](https://github.com/microsoft/PowerToys/commit/9f95d9b477c0acdaccef0589660e29f7464833d4)、[PowerToys PR #28611](https://github.com/microsoft/PowerToys/pull/28611)、[CopyQ · commit 93b19e3](https://github.com/hluk/CopyQ/commit/93b19e3e09e8b49db1e9501e95e3832eb6b09f17)、[CopyQ · CHANGES.md](https://github.com/hluk/CopyQ/blob/9c3e8f9261f06d2ac67ca4225491b75c1627e7e2/CHANGES.md)：长期运行进程中图形对象、部件和内存泄漏的修复；大标签页中的搜索不再阻塞界面；调整标签容量时保留固定项。对应条目：`TASK-18`、`DATA-12`、`DATA-19`。
- [Microsoft · Quality of Service](https://learn.microsoft.com/en-us/windows/win32/procthread/quality-of-service)、[PROCESS_POWER_THROTTLING_STATE](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/ns-processthreadsapi-process_power_throttling_state)、[CreateMemoryResourceNotification](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-creatememoryresourcenotification)、[WebView2 · MemoryUsageTargetLevel](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2_19?view=webview2-1.0.2849.39)：最小化和被遮挡窗口的 QoS 级别；EcoQoS；低内存通知；降低后台页面的内存目标。对应条目：`TASK-19`。
- [Apple · App Nap](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/AppNap.html)、[Prioritize Work at the App Level](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/PrioritizeWorkAtTheAppLevel.html)、[Minimize Timer Usage](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/Timers.html)、[Respond to Thermal State Changes](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/RespondToThermalStateChanges.html)、[Caching and Purgeable Memory](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/CachingandPurgeableMemory.html)、[DispatchSourceMemoryPressure](https://developer.apple.com/documentation/dispatch/dispatchsourcememorypressure)、[WWDC 2017 · Writing Energy Efficient Apps](https://devstreaming-cdn.apple.com/videos/wwdc/2017/238a3uic99uf9c6iw3/238/238_writing_energy_efficient_apps.pdf#page=67)：区分用户发起的任务和可延后的维护；定时器容差；热状态；内存压力事件与可清除内存；减少独立显卡的使用。对应条目：`TASK-19`、`TASK-08`。
- [GLib · GMemoryMonitor](https://docs.gtk.org/gio/iface.MemoryMonitor.html)、[Low Memory Monitor](https://hadess.pages.freedesktop.org/low-memory-monitor/gdbus-org.freedesktop.LowMemoryMonitor.html)、[xdg-desktop-portal · Memory Monitor](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.MemoryMonitor.html)、[Power Profile Monitor](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.PowerProfileMonitor.html)：Linux 上的低内存警告和省电配置。对应条目：`TASK-19`。
- [Google Chrome · Performance settings](https://support.google.com/chrome/answer/12929150?hl=en)、[Microsoft Edge · Sleeping tabs in Edge 105](https://blogs.windows.com/msedgedev/2022/12/06/sleeping-tabs-edge-105-sleep-before-discarding/)、[Mozilla Hacks · Tab unloading in Firefox 93](https://hacks.mozilla.org/2021/10/tab-unloading-in-firefox-93/)：用电池时的节能程序；内存紧张时卸载标签，保留填了一部分的表单、滚动位置和表单数据；以睡眠代替丢弃。对应条目：`TASK-19`、`TASK-14`。
- [Firefox · Process Manager](https://support.mozilla.org/en-US/kb/task-manager-tabs-or-extensions-are-slowing-firefox)、[VS Code · Release notes 1.23](https://code.visualstudio.com/updates/v1_23#_see-the-running-visual-studio-code-processes)：按进程、标签和扩展查看占用，并可卸载或结束。对应条目：`TASK-13`。
- [Firefox · PlacesExpiration.sys.mjs](https://github.com/mozilla-firefox/firefox/blob/a3178f3cbfac6e25d5bc7b6365c4ff520a42205e/toolkit/components/places/PlacesExpiration.sys.mjs)：在空闲时运行以节省电池的历史过期，使数据库保持在目标规模附近。对应条目：`TASK-19`、`DATA-12`。
- [Discord · "Restart on excessive memory usage" experiment](https://www.reddit.com/r/discordapp/comments/1pej7l7/restart_on_excessive_memory_usage_experiment/)：Discord 团队关于在严格条件下自动重启并保留草稿的公告。对应条目：`TASK-14`。

## NETWORK · 网络、离线与同步

- [Electron · Security](https://www.electronjs.org/docs/latest/tutorial/security)：安全传输与证书验证。对应条目：`NETWORK-08`、`TRUST-07`。
- [Apple · App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)：2.5.5 要求在 IPv6-only 网络中正常工作。对应条目：`NETWORK-09`。
- [JetBrains · HTTP Proxy](https://www.jetbrains.com/help/idea/settings-http-proxy.html)：测试经代理的连接、不走代理的地址，以及代理设置影响哪些连接。对应条目：`NETWORK-05`、`NETWORK-01`。
- [OBS · Stream Connection Troubleshooting](https://obsproject.com/kb/stream-connection-troubleshooting)、[Syncthing · Configuration](https://docs.syncthing.net/users/config.html)：绑定出口网卡与 IP 协议族；`disableFsync`、`ignoreDelete` 等选项旁的风险说明。对应条目：`NETWORK-05`、`SETTINGS-01`。
- [IETF · RFC 8252 OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html)、[Google · Blocking sign-in from embedded browser frameworks](https://developers.googleblog.com/2020/08/guidance-for-our-effort-to-block-less-secure-browser-and-apps.html)：通过系统浏览器登录并返回应用；服务提供方会拦截内嵌视图。对应条目：`NETWORK-07`。
- [WinSCP · Endurance preferences](https://winscp.net/eng/docs/ui_pref_resume)：重连间隔、时限与不限时重连。对应条目：`NETWORK-02`。
- [Claude Code · #112726](https://github.com/anthropics/claude-code/issues/112726)、[Tona · #1093](https://github.com/tobias-nawa/tona/issues/1093)：在需要门户登录的网络中丢失已保存的登录。对应条目：`NETWORK-02`。
- [Dropbox · Over storage limit](https://help.dropbox.com/storage-space/over-storage-limit)、[Microsoft · Storage quotas](https://support.microsoft.com/en-us/onedrive/microsoft-storage-quotas)、[Apple · iCloud Drive file status on Mac](https://support.apple.com/guide/mac-help/mchlc994344b/mac)、[Obsidian · Sync storage limits](https://obsidian.md/help/Obsidian%2BSync/Plans%2Band%2Bstorage%2Blimits)：达到存储配额或文件大小上限时的同步行为。对应条目：`NETWORK-04`。
- [Microsoft · Refresh stock quotes automatically in Excel](https://techcommunity.microsoft.com/blog/microsoft365insiderblog/refresh-stock-quotes-automatically-in-excel/4213516)、[Apple · Locate a device in Find My on Mac](https://support.apple.com/guide/findmy-mac/fmmc6c7ef383/mac)：显示数据最后更新的时间。对应条目：`NETWORK-03`。
- [Notion · Use pages offline](https://www.notion.com/help/use-pages-offline)：离线下载显示进度，子页面不随父页面下载，数据库只下载部分行。对应条目：`NETWORK-11`。
- [Microsoft · Manage drive space with Storage Sense](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/manage-drive-space-with-storage-sense)：设为始终保留在设备上的云文件不被自动回收。对应条目：`NETWORK-11`。
- [Zotero · Zotero and firewalls](https://www.zotero.org/support/kb/zotero_and_firewalls)：各项服务连接的域名。对应条目：`NETWORK-05`。
- [Jan · Settings](https://docs.jan.ai/desktop/settings)：把关闭证书验证作为企业代理下的办法。对应条目：`NETWORK-08`。
- [Zotero · Zotero data](https://www.zotero.org/support/zotero_data)：远端较新的变更可能覆盖本地恢复的数据。对应条目：`NETWORK-10`。
- [mpv · Manual · --tls-ca-file](https://mpv.io/manual/stable/#options-tls-ca-file)、[Raycast · Settings](https://manual.raycast.com/settings)：添加证书颁发机构，而不是关闭证书验证。对应条目：`NETWORK-08`。
- [Nextcloud Desktop · #5396](https://github.com/nextcloud/desktop/issues/5396)、[#5967](https://github.com/nextcloud/desktop/issues/5967)、[#6896](https://github.com/nextcloud/desktop/issues/6896)：不受信任证书的提示反复弹出。对应条目：`NETWORK-08`。
- [Electron · app `login` event](https://github.com/electron/electron/blob/v45.5.0/docs/api/app.md#event-login)、[VS Code · #241683](https://github.com/microsoft/vscode/issues/241683)、[Claude Code · #98631](https://github.com/anthropics/claude-code/issues/98631)：未处理时包括代理认证在内的认证一律取消，命令行入口或打包的桌面应用在需要认证的代理后无法连接。对应条目：`NETWORK-01`。
- [IETF · RFC 9846 §4.5.1](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.5.1)、[Electron · app `select-client-certificate` event](https://github.com/electron/electron/blob/v45.7.0/docs/api/app.md#event-select-client-certificate)、[VS Code · #349895](https://github.com/microsoft/vscode/issues/349895)、[Mattermost Desktop · #3570](https://github.com/mattermost/desktop/issues/3570)、[Electron · Breaking changes v45.8.2](https://github.com/electron/electron/blob/v45.8.2/docs/breaking-changes.md)、[Electron · #21172](https://github.com/electron/electron/issues/21172)、[Chromium · ssl_client_auth_cache.h](https://github.com/chromium/chromium/blob/156.0.8078.159/net/ssl/ssl_client_auth_cache.h)：没有合适的证书时，客户端不带证书继续握手；不处理客户端证书请求的桌面应用无法连接，即使请求是可选的；所选证书按主机记住。对应条目：`NETWORK-12`。
- [Microsoft Learn · ClientCertificateRequested](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/winrt/microsoft_web_webview2_core/corewebview2clientcertificaterequestedeventargs)、[Qt · QWebEngineClientCertificateSelection](https://doc.qt.io/qtwebengine/qwebengineclientcertificateselection.html)：用户取消后不带证书继续。对应条目：`NETWORK-12`。
- [GLib · GNetworkMonitor:network-metered](https://docs.gtk.org/gio/property.NetworkMonitor.network-metered.html)、[Microsoft Learn · OneDrive group policy](https://learn.microsoft.com/en-us/sharepoint/use-group-policy)、[Nextcloud Desktop · #6611](https://github.com/nextcloud/desktop/issues/6611)：系统会报告按流量计费的网络，同步客户端在这类网络上暂停并通知用户，用户可以选择继续。对应条目：`NETWORK-06`。
- [Microsoft Learn · NetworkCostType](https://learn.microsoft.com/en-us/uwp/api/windows.networking.connectivity.networkcosttype)、[NetworkConnectivityLevel](https://learn.microsoft.com/en-us/uwp/api/windows.networking.connectivity.networkconnectivitylevel)、[Apple · isConstrained](https://developer.apple.com/documentation/network/nwpath/isconstrained)、[isExpensive](https://developer.apple.com/documentation/network/nwpath/isexpensive)、[GLib · GNetworkConnectivity](https://docs.gtk.org/gio/enum.NetworkConnectivity.html)：系统报告的按流量计费网络、低数据模式和门户网络。对应条目：`NETWORK-06`、`NETWORK-01`。

## SYSTEM · 系统集成

- [XDG Desktop Portal](https://flatpak.github.io/xdg-desktop-portal/docs/)：[Background](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Background.html)、[Global Shortcuts](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.GlobalShortcuts.html)，沙箱中的登录启动与全局快捷键；桌面返回实际绑定的快捷键；Global Shortcuts 的 `Activated` 信号可携带激活令牌。对应条目：`SYSTEM-01`、`SYSTEM-04`、`SYSTEM-11`、`WINDOW-08`、`WINDOW-10`。
- [EnviousWispr · #5060](https://github.com/saurabhav88/EnviousWispr/issues/5060)、[PowerToys · #27612](https://github.com/microsoft/PowerToys/issues/27612)、[Cinnamon · #11773](https://github.com/linuxmint/cinnamon/issues/11773)：开启粘滞键后快捷键失效，或修饰键停在按下状态。对应条目：`SYSTEM-04`。
- [Coder Desktop · #119](https://github.com/coder/coder-desktop-windows/issues/119)：托盘面板的位置没有考虑任务栏所在的一边。对应条目：`SYSTEM-02`。
- [Microsoft · Win32 UX Guide · Notifications](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-notif)、[GNOME HIG · Notifications](https://developer.gnome.org/hig/patterns/feedback/notifications.html)：通知的撤回、前台行为与重提节奏。对应条目：`SYSTEM-03`。
- [Slack · Troubleshoot Slack notifications](https://slack.com/help/articles/360001559367-Troubleshoot-Slack-notifications)：已读会话仍显示徽标的失步情况。对应条目：`SYSTEM-14`。
- [Microsoft · WM_QUERYENDSESSION](https://learn.microsoft.com/en-us/windows/win32/shutdown/wm-queryendsession)、[WM_ENDSESSION](https://learn.microsoft.com/en-us/windows/win32/shutdown/wm-endsession)、[ShutdownBlockReasonCreate](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-shutdownblockreasoncreate)、[RegisterApplicationRestart](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-registerapplicationrestart)：关机前保存、说明阻止原因、系统更新后自动重启。对应条目：`SYSTEM-12`、`DATA-03`。
- [Raycast · Games](https://manual.raycast.com/games)、[Troubleshooting](https://manual.raycast.com/troubleshooting)：前台为游戏时暂停热键；系统更新后热键失效、非美式布局下与 AltGr 冲突、片段在部分应用中不展开。对应条目：`SYSTEM-15`、`SYSTEM-04`、`INPUT-26`、`WINDOW-10`。
- [PowerToys · PowerToys Run](https://learn.microsoft.com/en-us/windows/powertoys/run)、[Keyboard Manager](https://learn.microsoft.com/en-us/windows/powertoys/keyboard-manager)、[Awake](https://learn.microsoft.com/en-us/windows/powertoys/awake)、[mpv · 手册 · --stop-screensaver](https://mpv.io/manual/stable/#options-stop-screensaver)：全屏时忽略快捷键、选择显示器；被其他钩子干扰后重新启用；保持唤醒与保持屏幕点亮分开；不在播放时恢复屏保；Keyboard Manager 按物理键位重新映射按键。对应条目：`SYSTEM-08`、`SYSTEM-15`、`SYSTEM-04`、`WINDOW-13`、`INPUT-26`、`INPUT-04`。
- [Listary · Hotkey](https://help.listary.com/options-hotkey)、[Integration](https://help.listary.com/options-integration)：在全屏游戏和指定应用中禁用热键；再按一次热键的行为。对应条目：`SYSTEM-15`、`WINDOW-13`。
- [Clibor · 設定画面](https://chigusa-web.com/clibor/howto/settings/)、[CLaunch · 無効化](https://pyonky.github.io/CLaunch-Help/ja/optDisable.htm)、[CLaunchの機能を一時的に無効化する](https://pyonky.github.io/CLaunch-Help/ja/extSuspend.htm)：操作远程桌面时禁用热键；按应用和全屏禁用；托盘图标可辨认的暂停模式；双击间隔；粘贴按键与粘贴前等待；退出时删除历史。对应条目：`SYSTEM-15`、`SYSTEM-04`、`WINDOW-10`、`PRIVACY-07`。
- [Apple · NSPasteboard.AccessBehavior](https://developer.apple.com/documentation/appkit/nspasteboard/accessbehavior-swift.enum)：程序自行读取剪贴板需要授权，用户发起的粘贴始终允许。对应条目：`PRIVACY-10`。
- [VS Code · User interface](https://code.visualstudio.com/docs/getstarted/userinterface)、[JetBrains · Notifications](https://www.jetbrains.com/help/idea/notifications.html)：可回看已消失通知的集中入口。对应条目：`SYSTEM-16`。
- [Microsoft · Application User Model IDs](https://learn.microsoft.com/en-us/windows/win32/shell/appids)、[Electron · Notifications](https://www.electronjs.org/docs/latest/tutorial/notifications)：Windows 系统通知显示的来源身份。对应条目：`SYSTEM-03`。
- [Apple · SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice)：需要用户批准的登录项。对应条目：`SYSTEM-01`。
- [Microsoft · Application User Model IDs](https://learn.microsoft.com/en-us/windows/win32/shell/appids)：任务栏按 AppUserModelID 归组窗口和快捷方式，只有需要多个版本并存时才在 ID 中加入版本信息。对应条目：`SYSTEM-17`。
- [freedesktop.org · Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry/latest/recognized-keys.html)：`StartupWMClass`、`GenericName` 与 `Keywords`。对应条目：`SYSTEM-17`、`SYSTEM-07`。
- [Microsoft · Programmatic Identifiers](https://learn.microsoft.com/en-us/windows/win32/shell/fa-progids)：ProgID 下的 `DefaultIcon` 与 `FriendlyTypeName` 决定文件类型的图标和名称。对应条目：`SYSTEM-05`。
- [Apple · UTTypeIcons](https://developer.apple.com/documentation/bundleresources/information-property-list/utexportedtypedeclarations/uttypeicons)：macOS 11 起由系统按背景、徽标和文字合成文档图标。对应条目：`SYSTEM-05`。
- [freedesktop.org · Shared MIME-info Database](https://specifications.freedesktop.org/shared-mime-info/latest/)：Linux 上文件类型的注册、名称和图标命名。对应条目：`SYSTEM-05`。
- [Microsoft · Preview Handlers](https://learn.microsoft.com/en-us/windows/win32/shell/preview-handlers)：预览处理程序在隔离进程中运行。对应条目：`SYSTEM-18`。
- [Apple · macOS 15 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-15-release-notes)：Quick Look 生成器插件的支持正在移除，改用预览扩展和缩略图扩展。对应条目：`SYSTEM-18`。
- [Microsoft · Integrate a packaged desktop app with File Explorer](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/integrate-packaged-app-with-file-explorer)：Windows 11 第一级右键菜单要求 `IExplorerCommand` 与包标识。对应条目：`SYSTEM-19`。
- [Microsoft · Receive data with the Windows Share sheet](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)：作为分享目标需要包标识。对应条目：`SYSTEM-09`。
- [Microsoft · NOTIFYICONDATAW](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/ns-shellapi-notifyicondataw)：托盘图标的设置绑定 GUID 和可执行文件路径。对应条目：`SYSTEM-20`。
- [Microsoft · Customize the taskbar in Windows](https://support.microsoft.com/en-gb/windows/experience/personalization/customize-the-taskbar-in-windows)：Windows 11 的溢出区由用户控制哪些图标显示在任务栏上。对应条目：`SYSTEM-20`。
- [Microsoft · What do the OneDrive icons mean?](https://support.microsoft.com/en-us/onedrive/what-do-the-onedrive-icons-mean)：托盘图标分别表示暂停、未登录、同步失败和需要注意。对应条目：`SYSTEM-20`。
- [freedesktop.org · Status Notifier Item](https://specifications.freedesktop.org/status-notifier-item/latest-single/)：托盘项的状态、提示文字与宿主注册。对应条目：`SYSTEM-20`、`SYSTEM-11`。
- [Microsoft · The Taskbar](https://learn.microsoft.com/en-us/windows/win32/shell/taskbar)：任务栏重建后重新添加托盘图标。对应条目：`SYSTEM-11`。
- [Microsoft · StartupTask](https://learn.microsoft.com/en-us/uwp/api/windows.applicationmodel.startuptask)：打包应用的启动任务、显示名与用户禁用后的状态。对应条目：`SYSTEM-01`。
- [Electron · Issue #9827](https://github.com/electron/electron/issues/9827)：经 `Update.exe` 启动的应用在启动项中显示为"Update"。对应条目：`SYSTEM-01`。
- [freedesktop.org · Desktop Application Autostart Specification](https://specifications.freedesktop.org/autostart/latest/)：Linux 的登录启动项。对应条目：`SYSTEM-01`。
- [Apple · Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets)：小组件的内容、刷新与占位。对应条目：`SYSTEM-21`。
- [Microsoft · Widget states and UI](https://learn.microsoft.com/en-us/windows/apps/design/widgets/widgets-states-and-ui)：小组件的缓存、错误与未登录状态。对应条目：`SYSTEM-21`。
- [exelban/stats · Issue #2807](https://github.com/exelban/stats/issues/2807)：桌面小组件停在旧值，菜单栏正常。对应条目：`SYSTEM-21`。
- [Microsoft · Message duration](https://learn.microsoft.com/en-us/windows/win32/winauto/message-duration)：通知显示时长的系统设置。对应条目：`SYSTEM-16`。
- [Apple HIG · App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons)、[Microsoft Learn · Construct your Windows app's icon](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction)、[heise · Icons in macOS 26](https://heise.de/-11075561)：不符合平台外形或缺少主题变体的图标会被系统垫上底板。对应条目：`SYSTEM-07`。
- [KDE · #436388](https://bugs.kde.org/show_bug.cgi?id=436388)、[Electron · webContents v45.8.2](https://github.com/electron/electron/blob/v45.8.2/docs/api/web-contents.md)、[Electron · PrintToPDFOptions v45.8.2](https://github.com/electron/electron/blob/v45.8.2/docs/api/structures/print-to-pdf-options.md)、[Electron · #54326](https://github.com/electron/electron/issues/54326)：所选的页码范围被忽略，打印出整份文档。对应条目：`SYSTEM-09`。
- [Electron · #56066](https://github.com/electron/electron/issues/56066)：Linux 上全局菜单服务消失后，窗口菜单栏没有恢复。对应条目：`SYSTEM-11`。

## INSTALL · 安装、更新与卸载

- [Homebrew · Cask Cookbook](https://docs.brew.sh/Cask-Cookbook)：`auto_updates` 声明与 `zap` 清理范围。对应条目：`INSTALL-02`、`INSTALL-06`。
- [VS Code · Portable mode](https://code.visualstudio.com/docs/setup/portable)：便携分发与自动更新的关系。对应条目：`INSTALL-02`、`DATA-09`。
- [Mozilla · Install an older version of Firefox](https://support.mozilla.org/en-US/kb/install-older-version-firefox)：降级保护与配置数据。对应条目：`INSTALL-05`。
- [Microsoft · SmartScreen reputation and code signing](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)：已签名的新版本在积累信誉前仍可能触发警告。对应条目：`INSTALL-12`。
- [Microsoft · WebView2 distribution](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution)：运行时依赖的分发方式；Evergreen 运行时更新后，持续运行的应用仍使用旧版。对应条目：`INSTALL-09`、`INSTALL-08`。
- [Tauri · Updater](https://v2.tauri.app/plugin/updater/)、[Sparkle · Documentation](https://sparkle-project.org/documentation/)：更新包签名与内置公钥。对应条目：`INSTALL-07`。
- [NIST NVD · CVE-2024-39698](https://nvd.nist.gov/vuln/detail/CVE-2024-39698)：electron-updater 的签名校验可被绕过。对应条目：`INSTALL-07`。
- [NIST NVD · CVE-2026-95625](https://nvd.nist.gov/vuln/detail/CVE-2026-95625)：Tauri updater 2.12.0 之前的版本清单未签名，可被诱导降级。对应条目：`INSTALL-07`。
- [1Password · Windows 发布说明](https://releases.1password.com/windows/stable/)：退出时安装更新不自行重启；静默更新后不跳到前台；副窗口在活动显示器打开。对应条目：`INSTALL-03`、`WINDOW-08`、`WINDOW-12`。
- [PowerToys · Run PowerToys in administrator mode](https://learn.microsoft.com/en-us/windows/powertoys/administrator)、[Bandizip · 在网络映射驱动器上无法打开压缩文件](https://cn.bandisoft.com/bandizip/help/cannot-open-an-archive-in-a-network-mapped-drive/)：检测到提权进程时提示；提权进程看不到映射的网络驱动器。对应条目：`INSTALL-13`。
- [Microsoft · Win32 UX Guide · User Account Control](https://learn.microsoft.com/en-us/windows/win32/uxguide/winenv-uac)：只在需要管理员权限的任务上提权，完成后回到最低权限；需要提权的入口标盾牌图标。对应条目：`INSTALL-13`。
- [Microsoft · Using an UpgradeCode](https://learn.microsoft.com/en-us/windows/win32/msi/using-an-upgradecode)：跨版本升级时识别同一产品族。对应条目：`INSTALL-02`。
- [Apple · TN3127 Inside Code Signing: Requirements](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements)：代码身份与授权在版本之间的延续。对应条目：`INSTALL-02`。
- [Electron · app](https://www.electronjs.org/docs/latest/api/app)：`userData` 与 `sessionData` 的默认位置。对应条目：`INSTALL-02`、`MANAGED-02`。
- [VS Code · FAQ](https://code.visualstudio.com/docs/supporting/faq)：旧系统可用的最后版本。对应条目：`INSTALL-02`。
- [Sparkle · Publishing an update](https://sparkle-project.org/documentation/publishing/)：按最低系统版本和硬件要求筛选更新。对应条目：`INSTALL-04`。
- [Apple · Managing ongoing background processes in your Mac](https://developer.apple.com/documentation/appkit/managing-ongoing-background-processes-in-your-mac)、[VS Code · #338942](https://github.com/microsoft/vscode/issues/338942)：后台活动被关闭后，没有可见窗口或菜单栏图标的应用会被系统终止，更新可能因此中断。对应条目：`INSTALL-04`。
- [UiPath · Auto-updating client components](https://docs.uipath.com/orchestrator/standalone/2022.10/user-guide/auto-updating-client-components)、[Microsoft · Install Office on a custom VHD image](https://learn.microsoft.com/en-us/azure/virtual-desktop/install-office-on-wvd-master-image)：多人共用的机器上等产品空闲时再更新，强制更新前先提示。对应条目：`INSTALL-03`。
- [Obsidian · Settings](https://help.obsidian.md/settings)：分别显示应用版本和安装器版本。对应条目：`INSTALL-02`。
- [JetBrains Toolbox · FAQ](https://www.jetbrains.com/help/toolbox-app/frequently-asked-questions.html)：保留旧版本以便即时回滚。对应条目：`INSTALL-05`。
- [Google Chrome · Update Google Chrome](https://support.google.com/chrome/answer/95414?hl=en)、[Chromium · RelaunchNotification](https://github.com/chromium/chromium/blob/23c64e9eb7939c0571c952dc5dcbe5c8fde37aa5/components/policy/resources/templates/policy_definitions/Relaunch/RelaunchNotification.yaml)、[RelaunchNotificationPeriod](https://github.com/chromium/chromium/blob/23c64e9eb7939c0571c952dc5dcbe5c8fde37aa5/components/policy/resources/templates/policy_definitions/Relaunch/RelaunchNotificationPeriod.yaml)、[UpdateOnZeroWindowEnabled](https://github.com/chromium/chromium/blob/23c64e9eb7939c0571c952dc5dcbe5c8fde37aa5/components/policy/resources/templates/policy_definitions/Relaunch/UpdateOnZeroWindowEnabled.yaml)：重新启动后生效的更新；待重新启动时的提示方式和期限；所有窗口关闭后在后台重新启动。对应条目：`INSTALL-08`。
- [Slack · Support life cycle](https://slack.com/intl/en-gb/help/articles/1500001836081-Slack-support-life-cycle-for-operating-systems-app-versions-and-browsers)、[Zoom · Minimum versions](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061900)、[Software lifecycle policy](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0061130)、[Managed devices](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0057685)：低于最低版本的客户端被拒绝，网页版作为替代入口。对应条目：`INSTALL-14`。
- [Microsoft · Administrator protection](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/)：提权使用单独的用户配置，映射的驱动器和单点登录不可用。对应条目：`INSTALL-13`。
- [Apple · Upcoming changes to Rosetta support](https://developer.apple.com/news/?id=w5ngl9k2)、[macOS 26 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-26-release-notes)、[Microsoft · WMIC removal](https://support.microsoft.com/en-us/topic/windows-management-instrumentation-command-line-wmic-removal-from-windows-e9e83c7f-4992-477f-ba1d-96f694b8665d)：兼容层的停用与系统自带工具的移除。对应条目：`INSTALL-11`、`INSTALL-09`。
- [Microsoft · Smart App Control](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/overview)、[What is Smart App Control](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003)、[Apple · Safely open apps on your Mac](https://support.apple.com/en-us/102445)、[Updates to runtime protection in macOS Sequoia](https://developer.apple.com/news/?id=saqachfa)：系统如何拦截未签名的代码，以及用户如何放行。对应条目：`INSTALL-12`。
- [Windows IT Pro Blog · A unified future for app updates](https://techcommunity.microsoft.com/blog/windows-itpro-blog/introducing-a-unified-future-for-app-updates-on-windows/4416354)、[microsoft/windows-uop](https://github.com/microsoft/windows-uop/blob/8278913d76a077dd82dd04db843f89b044e7a8c1/README.md)：自行更新的 Windows 应用可以把更新的安排交给系统。对应条目：`INSTALL-03`。
- [Hermes Agent · #166430](https://github.com/NousResearch/hermes-agent/issues/166430)、[GitHub Desktop · #14139](https://github.com/desktop/desktop/issues/14139)、[Microsoft Learn · desktop2:FirewallRules](https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-desktop2-firewallrules)、[Microsoft Learn · Controlled folder access](https://learn.microsoft.com/en-us/defender-endpoint/controlled-folders)：安装路径随更新变化，每次更新后防火墙提示和文件夹访问拦截再次出现。对应条目：`INSTALL-12`。

## PRIVACY · 权限、账号与隐私

- [Electron · safeStorage](https://www.electronjs.org/docs/latest/api/safe-storage)：Linux 上的凭据保护取决于 secret store 后端。对应条目：`PRIVACY-03`。
- [RFC 9110 · Redirection](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4)：重定向时的凭据作用范围。对应条目：`PRIVACY-03`。
- [KeePass · FAQ](https://keepass.info/help/kb/faq.html)：只清除应用自己写入剪贴板的内容。对应条目：`PRIVACY-07`。
- [1Password · Auto-lock](https://support.1password.com/auto-lock/)：应用锁与空闲判断。对应条目：`PRIVACY-13`。
- [RFC 6455 · WebSocket Origin Considerations](https://www.rfc-editor.org/rfc/rfc6455.html#section-10.2)、[Microsoft · Named Pipe Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights)：本机服务与进程通信的访问边界。对应条目：`PRIVACY-09`。
- [VS Code · FAQ](https://code.visualstudio.com/docs/supporting/faq)、[Firefox · Shield studies](https://support.mozilla.org/en-US/kb/shield)：实验与遥测分开关闭；查看并退出当前生效的实验。对应条目：`PRIVACY-04`。
- [Audacity · Info for system administrators](https://support.audacityteam.org/au3/special-uses/info-for-system-administrators)：逐项关闭更新检查与云端模块。对应条目：`PRIVACY-04`、`INSTALL-03`。
- [秀丸エディタ · 動作環境－プライバシー](https://help.maruo.co.jp/hidemaru/html/070_Env_Privacy.html)、[サクラエディタ · 共通設定『全般』](https://sakura-editor.github.io/help/HLP000081.html)：各类历史分别清除或退出时自动清除；"全部关闭"与退出时的确认。对应条目：`PRIVACY-07`、`INPUT-14`。
- [Adobe Acrobat · Redact and sanitize PDFs](https://helpx.adobe.com/acrobat/desktop/protect-documents/redact-pdfs/redacting-sanitizing.html)、[PDF-XChange · Redacting and sanitizing](https://help.pdf-xchange.com/pdfxe11/redacting-pages-and-sanitizing-documents.html)：涂黑会永久移除内容，与尚未应用的标记区分。对应条目：`PRIVACY-11`。
- [LM Studio · Authentication](https://lmstudio.ai/docs/developer/core/authentication)：本地 API 服务的令牌验证。对应条目：`PRIVACY-09`。
- [nspasteboard.org](http://nspasteboard.org/)：剪贴板管理器不记录的机密与临时内容标记。对应条目：`PRIVACY-10`。
- [Keyboard Maestro · Accessibility Permission Problem](https://wiki.keyboardmaestro.com/assistance/Accessibility_Permission_Problem)：显示已授权却不生效的权限。对应条目：`PRIVACY-02`。
- [Apple · TN3179](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)、[TN3178](https://developer.apple.com/documentation/technotes/tn3178-checking-for-and-resolving-build-uuid-problems)、[Electron · #55101](https://github.com/electron/electron/issues/55101)：macOS 的本地网络授权，以及多个应用共用一个构建 UUID。对应条目：`PRIVACY-02`。
- [Microsoft · Share OneDrive files and folders](https://support.microsoft.com/en-us/office/share-onedrive-files-and-folders-9fcc2f7d-de0c-4cec-93b0-a82024800c07)、[Dropbox · Shared link permissions](https://help.dropbox.com/share/set-link-permissions)、[Notion · Public pages and web publishing](https://www.notion.com/help/public-pages-and-web-publishing)：分享的受众、期限，以及同一内容的多条访问途径。对应条目：`PRIVACY-14`。
- [Apple · iCloud sharing](https://support.apple.com/en-ca/guide/icloud/mmf736cbb463/icloud)、[Google Drive · Shared folders](https://support.google.com/drive/answer/13045066)、[Dropbox · Moving shared content](https://help.dropbox.com/delete-restore/delete-move-error)：移动内容会改变访问权限，继承的权限与直接授予的权限分开显示。对应条目：`PRIVACY-14`。
- [Signal · Read Receipts](https://support.signal.org/hc/en-us/articles/360007059812-Read-Receipts)、[Microsoft · Read receipts in Teams](https://support.microsoft.com/en-US/teams/chat/use-read-receipts-for-messages-in-microsoft-teams)、[Change your status in Teams](https://support.microsoft.com/en-us/teams/notifications-settings/change-your-status-in-microsoft-teams)、[Google · Docs activity dashboard](https://support.google.com/docs/answer/7378739)：关闭活动状态、对等影响、例外，以及自动离开的判断。对应条目：`PRIVACY-15`。
- [LibreOffice · Options › Security](https://help.libreoffice.org/latest/en-US/text/shared/optionen/01030300.html)：已保存的网络连接密码可以列出和删除。对应条目：`PRIVACY-03`。
- [Telegram · FAQ](https://telegram.org/faq)：活动会话可以查看，并可从其他设备结束。对应条目：`PRIVACY-05`。
- [Clibor · 设置](https://chigusa-web.com/clibor/howto/settings/)、[Q&A](https://chigusa-web.com/clibor/qa/receiving-data-in-history/)：延迟入库，以及历史中留下的占位文本。对应条目：`PRIVACY-10`。
- [Quicker · 常见问题](https://getquicker.net/KC/Manual/Doc/faq)、[秀丸エディタ · トラブル対策](https://help.maruo.co.jp/hidemaru/html/070_Env_Trouble.html)：与其他剪贴板监视程序的冲突，以及切换监视方式。对应条目：`PRIVACY-10`。
- [Microsoft Learn · Recall for developers](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/recall/)、[Microsoft Learn · SetWindowDisplayAffinity](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity)、[Signal · By default, Signal doesn't Recall](https://signal.org/blog/signal-doesnt-recall/)、[Brave · Blocking Recall](https://brave.com/privacy-updates/35-block-recall/)、[Electron · setContentProtection v45.7.0](https://github.com/electron/electron/blob/v45.7.0/docs/api/browser-window.md)：把窗口排除在截屏之外也能挡住 Recall，但可能影响辅助软件和远程协助，各平台能做到的范围也不同。对应条目：`PRIVACY-07`。
- [Apple · builtInSensorInaccessible](https://developer.apple.com/documentation/localauthentication/laenvironment/mechanismbiometry/builtinsensorinaccessible)、[Cryptomator · #4220](https://github.com/cryptomator/cryptomator/issues/4220)、[Electron · #37889](https://github.com/electron/electron/issues/37889)：合盖时内置生物识别传感器不可用，只用生物识别的解锁选项从设置中消失。对应条目：`PRIVACY-13`。
- [Apple · macOS 27.3 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-27_3-release-notes)：受保护文件夹和应用的部分授权，停用的"完全磁盘访问"设置链接，另行下载的 `CIRAWFilter` 资源，以及依赖 Rosetta 的插件的提示。对应条目：`PRIVACY-02`、`COMPONENT-02`、`INSTALL-11`。

## HELP · 帮助、反馈与诊断

- [Microsoft · Win32 UX Guide · Error Messages](https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error)、[Fluent 2 · Tooltip](https://fluent2.microsoft.design/components/web/react/core/tooltip/usage)：错误的呈现方式，说明控件不可用的原因与条件。对应条目：`HELP-03`。
- [LibreOffice · Troubleshoot Mode](https://help.libreoffice.org/latest/en-US/text/shared/01/profile_safe_mode.html)、[VS Code · Resolving extension issues with bisect](https://code.visualstudio.com/blogs/2021/02/16/extension-bisect)：安全模式与扩展二分排查。对应条目：`HELP-07`。
- [OBS · Known Application Conflicts](https://obsproject.com/kb/known-conflicts)：持续维护的覆盖层、安全软件和驱动冲突清单，附症状与处理方式。对应条目：`HELP-10`。
- [Krita · FAQ](https://docs.krita.org/en/KritaFAQ.html)：受控文件夹访问导致的保存失败、取词与沙箱软件导致的冻结、带备份的配置重置、排查数位板的日志查看器、启动慢的原因。对应条目：`HELP-03`、`HELP-10`、`SETTINGS-07`、`HELP-05`。
- [飞书 · 在 Windows 中使用飞书时出现白屏、卡顿、卡死、崩溃等问题怎么办](https://www.feishu.cn/hc/zh-CN/articles/413916844794)、[Firefox · Troubleshoot Firefox crashes](https://support.mozilla.org/en-US/kb/troubleshoot-firefox-crashes-closing-or-quitting)：飞书文章列出已知冲突软件及处理办法；Firefox 的 about:third-party 列出已载入的第三方模块及其厂商并可屏蔽。对应条目：`HELP-10`。
- [Blender · Troubleshooting · Startup](https://docs.blender.org/manual/en/latest/troubleshooting/startup.html)、[Crashes](https://docs.blender.org/manual/en/latest/troubleshooting/crash.html)：窗口不出现时的控制台输出与调试启动脚本。对应条目：`HELP-05`。
- [Apple HIG · Writing](https://developer.apple.com/design/human-interface-guidelines/writing)、[GNOME HIG · Writing style](https://developer.gnome.org/hig/guidelines/writing-style.html)、[Microsoft · Win32 UX Guide · Text](https://learn.microsoft.com/en-us/windows/win32/uxguide/text-ui)：界面与文档中的术语一致。对应条目：`HELP-04`。
- [1Password · Create a diagnostics report](https://support.1password.com/diagnostics/)、[Mozilla · HTTP Logging](https://firefox-source-docs.mozilla.org/networking/http/logging.html)、[Zoom · Gathering client logs](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060047)：无法解锁时的诊断，以及详细日志的开始、停止与敏感性。对应条目：`HELP-05`。
- [JetBrains · Reporting issues](https://www.jetbrains.com/help/pycharm/reporting-issues.html)、[YouTrack · Issue and comment visibility](https://www.jetbrains.com/help/youtrack/cloud/set-visibility-of-issue-or-comment.html)：发送前审阅诊断包，以及限制附件的可见范围。对应条目：`HELP-06`。
- [Microsoft · Help (Windows UX Guide)](https://learn.microsoft.com/en-us/windows/win32/uxguide/winenv-help)：帮助链接指向具体主题，触发帮助的界面保持打开。对应条目：`HELP-04`。
- [LibreOffice · tdf#122355](https://bugs.documentfoundation.org/show_bug.cgi?id=122355)：对话框的帮助按钮只打开帮助首页。对应条目：`HELP-04`。
- [Microsoft · Wizards (Windows UX Guide)](https://learn.microsoft.com/en-us/windows/win32/uxguide/win-wizards)：返回上一步时保留用户的选择。对应条目：`HELP-01`。
- [Apple · Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)：跳过的教程不再自动显示，保留查看入口。对应条目：`HELP-01`。
- [Microsoft · Teaching tip](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/dialogs-and-flyouts/teaching-tip)：功能提示可关闭，避免过于频繁。对应条目：`HELP-01`。

## FIND · 搜索与筛选

- [JetBrains · Search Everywhere](https://www.jetbrains.com/help/idea/searching-everywhere.html)、[Obsidian · Search](https://obsidian.md/help/plugins/search)：搜索范围、排除条件与查询说明。对应条目：`FIND-01`、`FIND-03`。
- [Obsidian · 1.8.2 更新说明](https://obsidian.md/changelog/2025-01-22-desktop-v1.8.2/)：在文件列表中自动显示当前文件的位置。对应条目：`FIND-02`。
- [Obsidian · Bookmarks](https://obsidian.md/help/plugins/bookmarks)、[サクラエディタ · ブックマーク](https://sakura-editor.github.io/help/HLP000205.html)：对象与行的个人标记。对应条目：`FIND-05`。
- [Microsoft · HDITEM](https://learn.microsoft.com/en-us/windows/win32/api/commctrl/ns-commctrl-hditema)、[W3C APG · Sortable Table](https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/sortable-table/)：标出排序的列和方向。对应条目：`FIND-03`。

## TRUST · 外来内容

- [Microsoft 365 · What is Protected View?](https://support.microsoft.com/en-us/office/collab-files/what-is-protected-view)、[VS Code · Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)、[LibreOffice · Macro Security](https://help.libreoffice.org/latest/en-GB/text/shared/optionen/macrosecurity.html)：受限模式查看与放行范围。对应条目：`TRUST-01`、`TRUST-02`。
- [Mozilla · Remote Content in Messages](https://support.mozilla.org/en-US/kb/remote-content-in-messages)、[Thunderbird's Scam Detection](https://support.mozilla.org/en-US/kb/thunderbirds-scam-detection)：外来内容的网络请求与链接目标核验。对应条目：`TRUST-03`、`TRUST-04`。
- [MITRE · CWE-22 Path Traversal](https://cwe.mitre.org/data/definitions/22.html)：归档导入越界写入。对应条目：`TRUST-05`。
- [Klenba · #7](https://github.com/klenba/klenba/issues/7)、[Drop · #246](https://github.com/essefsina/Drop/issues/246)、[Dropbox · Symlinks](https://help.dropbox.com/sync/symlinks)、[Syncthing · FAQ](https://docs.syncthing.net/users/faq.html#what-things-are-synced)：同步或分享含有外部链接的文件夹。对应条目：`TRUST-05`。
- [Microsoft · IAttachmentExecute::Save](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iattachmentexecute-save)：保存下载内容时附加来源标记。对应条目：`TRUST-06`。
- [Unicode · UTS #39 Security Mechanisms](https://www.unicode.org/reports/tr39/)、[Chromium · IDN in Google Chrome](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md)：混合字母与易混淆字符的域名，以及何时以 Punycode 显示。对应条目：`TRUST-04`。
- [Joplin · GHSA-hff8-hjwv-j9q7](https://github.com/laurent22/joplin/security/advisories/GHSA-hff8-hjwv-j9q7)：笔记中的图表生成的链接，在预览中导致了命令执行。对应条目：`TRUST-07`。
- [Chromium · Security Considerations for Browser UI](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/security/security-considerations-for-browser-ui.md)：内容无法覆盖的可信界面，以及提示刚出现时忽略输入。对应条目：`TRUST-07`、`TRUST-08`。
- [Element · GHSA-wrcp-5v3v-3j6v](https://github.com/element-hq/element-web/security/advisories/GHSA-wrcp-5v3v-3j6v)：内容安全策略挡住脚本后仍可注入的钓鱼 HTML。对应条目：`TRUST-08`。
- [Adobe · Validate digital signatures](https://helpx.adobe.com/acrobat/desktop/e-sign-documents/manage-digital-signatures/validate-digital-sign.html)：分别显示内容完整性、签署者证书和时间戳的验证状态。对应条目：`TRUST-09`。
- [LibreOffice · Security Advisories](https://www.libreoffice.org/security/)：CVE-2024-7788：修复模式重建的文件所报告的签名状态对恢复后的文件并不成立。对应条目：`TRUST-09`。
- [7-Zip · History](https://7-zip.org/history.txt)：24.03 起，RAR 字典大于 4 GB 时图形界面先征得用户同意。对应条目：`TRUST-10`。
- [WinRAR · What's new](https://www.win-rar.com/whatsnew.html)：7.00 起，字典超过设置中的上限时提示取消或继续，以防意外的大量内存分配。对应条目：`TRUST-10`。
- [Check Point Research · Microsoft Teams impersonation and spoofing vulnerabilities](https://research.checkpoint.com/2025/microsoft-teams-impersonation-and-spoofing-vulnerabilities-exposed/)：被修改却未标明已编辑的消息。对应条目：`TRUST-08`。

## EXTEND · 扩展与插件

- [Obsidian · Plugin security](https://obsidian.md/help/plugin-security)、[VS Code · Extension runtime security](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)、[Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)：扩展的实际权限、发布者信任与停用管理。对应条目：`EXTEND-01`、`EXTEND-02`、`EXTEND-04`。
- [VS Code · 1.92 更新说明](https://code.visualstudio.com/updates/v1_92)：扩展更新后包含可执行代码时重新征求同意；手动安装的扩展默认不自动更新。对应条目：`EXTEND-03`、`FAIR-02`。

## AUTOMATE · 外部自动化

- [LibreOffice · Starting the software with parameters](https://help.libreoffice.org/latest/en-US/text/shared/guide/start_parameters.html)、[Apple · Run shortcuts from the command line](https://support.apple.com/guide/shortcuts-mac/run-shortcuts-from-the-command-line-apd455c82f02/mac)：命令行入口、退出码与无界面执行。对应条目：`AUTOMATE-03`、`AUTOMATE-01`、`SYSTEM-10`。
- [Microsoft · UI Automation Control Patterns](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-controlpatternsoverview)、[Use the AutomationId Property](https://learn.microsoft.com/en-us/dotnet/framework/ui-automation/use-the-automationid-property)：可驱动界面中的对象标识与操作。对应条目：`AUTOMATE-02`、`A11Y-03`。
- [Sketch · MCP server](https://www.sketch.com/docs/mcp-server/)、[1Password · CLI app integration](https://developer.1password.com/docs/cli/app-integration/)：由用户开启、可撤销的委托接口。对应条目：`AUTOMATE-04`。
- [GNOME · Search Provider](https://developer.gnome.org/documentation/tutorials/search-provider.html)：系统搜索中的对象结果，查询时不改变应用界面。对应条目：`AUTOMATE-02`。
- [Microsoft · Detect and filter callers for App Actions](https://learn.microsoft.com/en-us/windows/ai/app-actions/actions-filter-caller)：限制发现与执行授权是两回事。对应条目：`AUTOMATE-04`。
- [Apple · Adding your app's content to Spotlight indexes](https://developer.apple.com/documentation/corespotlight/adding-your-app-s-content-to-spotlight-indexes)：删除内容时移除对应的索引条目。对应条目：`AUTOMATE-02`。

## LICENSE · 许可、试用与到期

- [1Password · Frozen account](https://support.1password.com/frozen-account/)、[JetBrains · Offline use and activation](https://sales.jetbrains.com/hc/en-gb/articles/206544169-Do-I-need-and-internet-connection-to-activate-and-use-JetBrains-products)、[Sketch · Move a license to another device](https://www.sketch.com/support/mac-only-licenses/move-to-another-device/)、[Obsidian · License](https://obsidian.md/license)：到期后取回工作、离线验证与设备迁移。对应条目：`LICENSE-02`、`LICENSE-03`、`LICENSE-04`。

## MANAGED · 组织部署与受管环境

- [VS Code · Enterprise](https://code.visualstudio.com/docs/enterprise/overview)：[更新管理](https://code.visualstudio.com/docs/enterprise/updates)与[扩展管理](https://code.visualstudio.com/docs/enterprise/extensions)。对应条目：`MANAGED-05`、`MANAGED-03`、`INSTALL-03`。
- [Microsoft · Create an offline installation of Visual Studio](https://learn.microsoft.com/en-us/visualstudio/install/create-an-offline-installation-of-visual-studio)、[JetBrains · IntelliJ IDEA installation guide](https://www.jetbrains.com/help/idea/installation-guide.html)：离线布局、静默安装与安装范围。对应条目：`MANAGED-04`、`MANAGED-01`、`MANAGED-02`。
- [Microsoft · Teams for VDI](https://learn.microsoft.com/en-us/microsoftteams/teams-client-vdi-requirements-deploy)、[Google · Chrome roaming user profiles](https://support.google.com/chrome/a/answer/7349337)、[Citrix · Profile Management include and exclude items](https://docs.citrix.com/en-us/profile-management/2511/configure/include-and-exclude-items)：哪些目录随配置文件漫游，哪些缓存可以排除。对应条目：`MANAGED-02`。

## FAIR · 尊重用户选择

- [Microsoft · How Microsoft identifies malware and potentially unwanted applications](https://learn.microsoft.com/en-us/defender-xdr/criteria)：捆绑、误导与默认选项。对应条目：`FAIR-02`、`FAIR-03`。
- [1Password · Manage your subscription](https://support.1password.com/manage-subscription/)：取消订阅的入口与不同购买渠道。对应条目：`FAIR-04`。
- [Apple · App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)：5.1.1(v) 账号删除。对应条目：`PRIVACY-06`。
- [VS Code · 1.96 更新说明](https://code.visualstudio.com/updates/v1_96)：用户卸载的预装扩展重启后不再重装。对应条目：`FAIR-02`。
- [elementary · AppCenter publishing requirements](https://github.com/elementary/docs/blob/ec87629813c55ab72d5ccceb94e896c55c2a24a4/appcenter/publishing-requirements.md#L83)：应用在安装或更新后不自行打开网页。对应条目：`FAIR-03`、`HELP-08`。
- [Raycast · Settings](https://manual.raycast.com/settings)：整体关闭 AI，并可查看和编辑 Memory 记住的内容。对应条目：`FAIR-03`。

## COMPONENT · 随附组件与辅助进程

- [FFmpeg · License and Legal Considerations](https://www.ffmpeg.org/legal.html)：随附组件的许可说明与源码获取。对应条目：`COMPONENT-04`。
- [Microsoft · IAudioSessionControl::SetDisplayName](https://learn.microsoft.com/en-us/windows/win32/api/audiopolicy/nf-audiopolicy-iaudiosessioncontrol-setdisplayname)：辅助进程在音量合成器中的显示名称。对应条目：`COMPONENT-03`。

## MEDIA · 播放与采集

- [Microsoft · System Media Transport Controls](https://learn.microsoft.com/en-us/windows/apps/develop/media-playback/integrate-with-systemmediatransportcontrols)、[freedesktop · MPRIS](https://specifications.freedesktop.org/mpris/latest/)、[Apple HIG · Playing audio](https://developer.apple.com/design/human-interface-guidelines/playing-audio)：系统媒体控制。对应条目：`MEDIA-01`。
- [Microsoft · User-Mode Audio Components](https://learn.microsoft.com/en-us/windows/win32/coreaudio/user-mode-audio-components)：共享与独占访问对其他应用的影响。对应条目：`MEDIA-02`。
- [Microsoft Learn · ERole](https://learn.microsoft.com/en-us/windows/win32/api/mmdeviceapi/ne-mmdeviceapi-erole)、[Telegram Desktop · #27465](https://github.com/telegramdesktop/tdesktop/issues/27465)：Windows 单独的默认通信设备。对应条目：`MEDIA-02`。
- [Apple · Capturing screen content in macOS](https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-in-macos)：窗口、应用与显示器的采集范围。对应条目：`MEDIA-05`。
- [mpv · 手册 · --cursor-autohide](https://mpv.io/manual/stable/#options-cursor-autohide)、[IrfanView · Full screen properties](https://www.irfanview.net/help/guida/hlp_propertiesx_full_screen.htm)：一段无操作后隐藏指针，可只在全屏时隐藏；全屏中临时切换的显示选项不改写保存的设置。对应条目：`MEDIA-07`、`SETTINGS-05`。
- [KDE · #526246](https://bugs.kde.org/show_bug.cgi?id=526246)、[OBS Studio · #14064](https://github.com/obsproject/obs-studio/pull/14064)：被采集的窗口关闭后，采集可能转到另一个从未选择的窗口。对应条目：`MEDIA-05`。
- [W3C · Screen Capture](https://www.w3.org/TR/2026/WD-screen-capture-20260827/)、[Microsoft Teams · Share sound from your computer](https://support.microsoft.com/en-us/teams/meetings/share-sound-from-your-computer-in-microsoft-teams-meetings-or-live-events)：共享声音需要用户同意，声音的范围可能大于所共享的窗口。对应条目：`MEDIA-05`。
- [Apple · SCContentSharingPicker](https://developer.apple.com/documentation/screencapturekit/sccontentsharingpicker)、[Electron · Breaking changes](https://github.com/electron/electron/blob/v45.8.2/docs/breaking-changes.md)：系统的共享内容选择器，以及屏幕采集的权限名称。对应条目：`MEDIA-05`。
- [BigBlueButton · #25622](https://github.com/bigbluebutton/bigbluebutton/issues/25622)、[Voxtype · #556](https://github.com/peteonrails/voxtype/issues/556)：焦点或修饰键变化、输入设备重新枚举后，松开按住说话键麦克风仍然开着。对应条目：`MEDIA-04`。
- [Signal Desktop · #5755](https://github.com/signalapp/Signal-Desktop/issues/5755)、[Microsoft Learn · CameraOcclusionInfo](https://learn.microsoft.com/en-us/uwp/api/windows.media.devices.cameraocclusioninfo)：通话开始前耳机已切换到通话音质；检测摄像头盖板是否合上。对应条目：`MEDIA-04`。

## TRANSFER · 传输结果的交付

- [aria2 · 手册](https://aria2.github.io/manual/en/html/aria2c.html)：完整性校验、续传与 RPC 访问控制。对应条目：`TRANSFER-01`、`TASK-04`、`PRIVACY-09`。

## 附录 A 的技术栈文档

- **Microsoft**：[Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`）、[LowLevelKeyboardProc](https://learn.microsoft.com/en-us/windows/win32/winmsg/lowlevelkeyboardproc)、[NCSI troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-ncsi-guidance)、[How packaged desktop apps run](https://learn.microsoft.com/en-us/windows/msix/desktop/desktop-to-uwp-behind-the-scenes)、[Flexible virtualization](https://learn.microsoft.com/en-us/windows/msix/desktop/flexible-virtualization)、[Keyboard shortcuts in Windows](https://support.microsoft.com/en-us/accessibility/windows/keyboard-shortcuts-in-windows)、[GetGuiResources](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getguiresources)、[SetProcessInformation](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation)。对应条目：`COMPONENT-03`、`SYSTEM-04`、`NETWORK-01`、`DATA-09`、`SETTINGS-04`、`SYSTEM-02`、`A11Y-01`、`TASK-18`、`TASK-19`。
- **Linux**：[prctl(2)](https://man7.org/linux/man-pages/man2/prctl.2.html)（`PR_SET_PDEATHSIG`）、[xdg-activation](https://github.com/wayland-mirror/wayland-protocols/blob/1.45/staging/xdg-activation/xdg-activation-v1.xml)、[GMemoryMonitor](https://docs.gtk.org/gio/iface.MemoryMonitor.html)。对应条目：`COMPONENT-03`、`WINDOW-08`、`WINDOW-10`、`TASK-19`。
- **Electron**：[net](https://www.electronjs.org/docs/latest/api/net/)、[globalShortcut](https://www.electronjs.org/docs/latest/api/global-shortcut)、[BrowserWindow](https://www.electronjs.org/docs/latest/api/browser-window)、[app.getLoginItemSettings](https://github.com/electron/electron/blob/81db417caaa937d31c43d144970050c8f271ad5e/docs/api/app.md#appgetloginitemsettingsoptions-macos-windows)、[Application Menu](https://github.com/electron/electron/blob/81db417caaa937d31c43d144970050c8f271ad5e/docs/tutorial/application-menu.md#using-standard-os-menu-roles)、[BaseWindow](https://www.electronjs.org/docs/latest/api/base-window)、[powerMonitor](https://www.electronjs.org/docs/latest/api/power-monitor)、[CPUUsage](https://www.electronjs.org/docs/latest/api/structures/cpu-usage)、[Breaking Changes](https://www.electronjs.org/docs/latest/breaking-changes)、[How Electron went Wayland-native](https://www.electronjs.org/blog/tech-talk-wayland)。对应条目：`FILE-01`、`DISPLAY-03`、`NETWORK-01`、`NETWORK-08`、`SYSTEM-04`、`DISPLAY-08`、`WINDOW-02`、`SYSTEM-01`、`INPUT-01`、`INPUT-24`、`TASK-08`、`TASK-13`、`TASK-18`、`TASK-19`。
- **Tauri**：[Security](https://v2.tauri.app/security/)、[Capabilities](https://v2.tauri.app/security/capabilities/)。对应条目：`TRUST-07`。
- **Qt**：[QSaveFile](https://doc.qt.io/qt-6/qsavefile.html)、[QFileSystemWatcher](https://doc.qt.io/qt-6/qfilesystemwatcher.html)、[Qt::TimerType](https://doc.qt.io/qt-6/qt.html#TimerType-enum)。对应条目：`DATA-06`、`DATA-07`、`TASK-08`。
- **Apple**：[Updating helper executables from earlier versions of macOS](https://developer.apple.com/documentation/servicemanagement/updating-helper-executables-from-earlier-versions-of-macos)、[Configuring the hardened runtime](https://developer.apple.com/documentation/xcode/configuring-the-hardened-runtime)、[NSApplication.helpMenu](https://developer.apple.com/documentation/appkit/nsapplication/helpmenu)、[Mac keyboard shortcuts](https://support.apple.com/102650)、[ProcessInfo](https://developer.apple.com/documentation/foundation/processinfo)、[macOS 27 Release Notes](https://developer.apple.com/documentation/macos-release-notes/macos-27-release-notes)。对应条目：`SYSTEM-01`、`INSTALL-09`、`INPUT-01`、`SYSTEM-02`、`TASK-19`、`INPUT-09`、`INPUT-10`、`INSTALL-11`。
- **Node.js**：[Enterprise network configuration](https://nodejs.org/learn/http/enterprise-network-configuration)、[CLI v22.23.0](https://nodejs.org/download/release/v22.23.0/docs/api/cli.html#--use-system-ca)。对应条目：`NETWORK-01`、`NETWORK-08`。
- **Python**：[ssl](https://docs.python.org/3.14/library/ssl.html#ssl.SSLContext.load_default_certs)、[truststore v0.10.4](https://github.com/sethmlarson/truststore/blob/v0.10.4/README.md)。对应条目：`NETWORK-08`。
- **Java**：[JSSE Reference Guide](https://docs.oracle.com/en/java/javase/25/security/java-secure-socket-extension-jsse-reference-guide.html)。对应条目：`NETWORK-08`。
