# SPEC-001 เครื่องมือเตรียมไฟล์เสียงเป็นชุด

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

ใช้ในเครื่องผ่านคำสั่ง `book-audio`

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | รันจากไฟล์รายการแล้วตรวจผลได้ครบรอบ | `tests/test_cli.py`: "test_cli_runs_local_manifest_and_verifies_result" |
| AC-02 | ไม่เขียนทับผลเดิม | `tests/test_batch.py`: "test_batch_directory_publish_does_not_overwrite_existing_output" |
| AC-03 | สองงานพร้อมกันเผยแพร่ครั้งเดียว | `tests/test_concurrency.py`: "test_two_same_key_processes_publish_once" |
| AC-04 | ไฟล์ต้นทางที่เปลี่ยนหลังตรวจถูกปฏิเสธ | `tests/test_engine.py`: "test_render_rejects_source_changed_after_validation_before_running_ffmpeg" |
| AC-05 | ผลที่จะใหญ่เกินกำหนดถูกปฏิเสธก่อนเริ่ม | `tests/test_engine.py`: "test_render_rejects_predicted_output_over_cap_before_invoking_ffmpeg" |
| AC-06 | ทำระดับเสียงตามเป้าไม่ได้ต้องบอกว่าไม่ผ่าน | `tests/test_engine.py`: "test_render_extreme_crest_source_fails_closed_when_target_is_unreachable" |
| AC-07 | เสียงไม่เลื่อนจากต้นฉบับ | `tests/test_engine.py`: "test_limiter_recovery_keeps_output_time_aligned_with_source" |
| AC-08 | ลบข้อมูลแฝงในไฟล์ต้นทาง | `tests/integration/test_ffmpeg_pipeline.py`: "test_render_explicitly_drops_global_and_stream_metadata" |

## นอกขอบเขต

การมิกซ์เสียง และการตัดสินว่าฟังดีหรือไม่ ซึ่งต้องใช้คนฟัง
