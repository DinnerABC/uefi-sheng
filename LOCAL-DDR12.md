# Local sheng DDR12 memory snapshot / 本机 DDR12 内存快照

Base / 基线: `4e782bdcb040f3e5b1754b7f11f28a75e1a98871`.
Pair with / 配套 Core: `DinnerABC/UniXNU`, `feat/sheng-12gb-memory`,
macOS 27.3 / 26C5035r, XNU 12377.121.6.

Only MemoryMapLib.c, MemoryMapLib.inf and ShengBootMemoryDxe.c carry the
memory changes. DDR12 validates ABL banks/reservations, clips existing free
ranges, preserves handoff inputs, exposes verified-free high RAM and skips
later DXE additions. Invalid DDR12 input stops rather than using a fallback
map. The original 8 GiB implementation remains a separate path.

仅包含上述三个内存文件的修改；DDR12 校验 ABL bank/保留区，裁剪既有映射，保留
交接输入，导出已核对的高地址空闲内存，并跳过后续 DXE 添加；校验失败停止。
日志、设备名 PCD 与 AdvancedLogDxe 配置未纳入。

The production memory files match the local integration source at snapshot
time. Historical mixed builds reported about 10.70 GiB managed memory on
one DDR12 unit; that does not qualify this isolated combination or all units.
No image build, device access, flash or reboot was performed for this snapshot.

生产内存源码与整理时集成树一致。历史混合构建曾在本机读回约 10.70 GiB 内核管理
总量，不代表此独立组合或全部批次已验证。本轮未构建镜像、连接设备、刷写或重启。

The original host test lacks the newly used FDT interfaces. A temporary
adapter with upstream libfdt passed its existing 8 GiB cases with strict
Clang warnings and UBSan under Homebrew Python 3.14. This is not a DDR12
host or hardware qualification. See the paired Core's bilingual
`docs/porting/sheng-ddr12-local.md` for dependencies and remaining checks.

原 host harness 未适配新增 FDT 接口。临时使用上游 libfdt 适配后，原有 8 GiB
用例的严格编译与 UBSan 通过；这不等于 DDR12 主机或硬件验证。详见配套 Core 的
中英文说明。swap 候选独立保存在 Core 中，未加入补丁 series。
