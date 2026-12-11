# Graph Report - pdf-inspector  (2026-12-11)

## Corpus Check
- 149 files · ~622,953 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 179 file(s) not represented in the graph (top: .bcmap 168, (none) 6, .ttf 2)
- WARNING: 179 of 377 files seen (47%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 6385 nodes · 16907 edges · 251 communities (218 shown, 33 thin omitted)
- Extraction: 87% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 2241 edges (avg confidence: 0.84)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `72a3cdf9`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- integration_tests.rs
- src/lib.rs
- extractor/mod.rs
- content_stream.rs
- detector.rs
- fusion.rs
- markdown/mod.rs
- underline.rs
- detect_rects.rs
- layout.rs
- pipeline.rs
- oar.rs
- types.rs
- bidi.rs
- text_utils.rs
- models.rs
- test.mjs
- content_scan_tests.rs
- tables/mod.rs
- postprocess.rs
- extract_page_text_items_with_options
- detect_heuristic.rs
- detect_lines.rs
- display_frame.rs
- vision/mod.rs
- extract_text_with_positions_mem
- xobjects.rs
- word_gaps.rs
- PdfError
- extract_tables_with_structure_cells_mem
- xref_repair.rs
- structured.rs
- extract_pages_markdown_mem
- fonts.rs
- convert.rs
- tounicode.rs
- TextItem
- scripts.rs
- python.rs
- pdfium.rs
- StructRole
- text_paint.rs
- Document
- format.rs
- Document
- wasm/src/lib.rs
- RenderedPage
- overlong_numerals.rs
- extract_text_from_operand
- heading.rs
- Document
- ContentScanState<'a>
- text_quality.rs
- publish
- MarkdownOptions
- extract_tables_in_regions_mem
- grid.rs
- bench_opendataloader.py
- analysis.rs
- package.json
- make_item
- base14.rs
- ToUnicodeCMap
- furniture.rs
- latex.rs
- .new
- Output
- stale_cmap_tests.rs
- extract_tables_in_regions_mem_with_options
- Table
- clip_boundaries.rs
- content_scan.rs
- pdf2md.rs
- blank_glyph_tests.rs
- math_glyphs.rs
- is_pdf_whitespace
- decode_page_font_string
- merge_text_items_with_clips
- catch_panic
- PdfWriter
- make_text_item
- detect_pdf.rs
- pages.yml
- version.py
- content_decode.rs
- type1.rs
- napi/src/lib.rs
- content_resources.rs
- font_style
- extract_text_in_regions_mem
- rtl_fixtures.rs
- probe_backend_evidence.py
- horizontal_scale.rs
- tounicode_mac_order_tests.rs
- make_font_metadata_fixtures.py
- structure_tree.rs
- fixture_path
- parse_struct_element_dict
- extract_page_text_items
- item
- detect_struct.rs
- snap_edges
- candidate
- detect_table_in_region
- make_minimal_text_pdf
- form_bbox_repair.rs
- detect_tables_with_page_width
- build_encoding_cmap_from_font
- error
- BoldSource
- preprocess.rs
- StructElement
- parse_binary_cmap
- math_latex.rs
- fixture_bytes
- symbol_rewrite_evidence.rs
- symbolic_font_fixtures.rs
- with
- math/mod.rs
- build_gid_to_unicode
- with
- object
- Freon 12
- build_truetype
- hashmap
- test_python.py
- make_item_fs
- glyph.rs
- detect_chart_regions
- TestExtractTextInRegions
- Changelog
- lay_out
- publish
- build
- pdf-inspector.mjs
- .painted
- classify.rs
- position_options
- name
- publish
- with
- pdf-inspector
- Document
- minimal_truetype_subset_with
- README.md
- Line
- ci.yml
- steps
- publish-wasm.yml
- test_probe_backend_evidence.py
- score_text
- paint_pdf
- pdf-inspector
- pdf-inspector
- with
- build
- check-version
- PdfType
- compose_detached_spacing_accents
- FontClass
- pdf-inspector
- build
- jobs
- steps
- check-version
- probe-indent.mjs
- PdfResult
- extract_text_in_regions_bytes
- and Report to Employer
- TestErrors
- TestExtractTextWithPositions
- pdf-inspector
- Usage
- check-version
- steps
- API
- PDF Inspector
- NoOutline
- Object
- FontEncoding
- MathGate
- try_split_financial_item
- TestFontMetadata
- @firecrawl/pdf-inspector-wasm
- OCR runtime setup
- ocr
- Quick start
- numbered_glyph_name
- ItemType
- gap_fill_class
- font_metadata_items
- [1.18.0] - 2026-09-07
- sys
- FontUse
- on
- include
- on
- sdist
- on
- build
- permissions
- publish
- PdfType
- ScanStrategy
- Level
- ProgramFallback
- TestVisiblePageBoxFrame
- TestClassifyPdf
- [1.19.0] - 2026-09-09
- [1.20.0] - 2026-09-14
- [1.21.0] - 2026-09-18
- [1.22.0] - 2026-09-20
- [1.24.0] - 2026-09-22
- Publishing
- steps
- steps
- smoke-test
- TestMultipleFixtures
- Security Policy
- shannon-entropy-p1-2.md
- [1.23.0] - 2026-09-21
- [1.25.0] - 2026-09-25
- [1.26.0] - 2026-11-13
- CmapKind
- env
- adobe_korea1.rs
- CoordinateFrame
- PositionedBlockKind
- Third-party font licences
- hebrew_visual_order.md
- real-estate-pricing.md
- [1.22.1] - 2026-09-20
- [1.27.1] - 2026-11-24
- author_block_superscripts.md
- rtl_hebrew_visual_words.md
- rtl_hebrew_visual_words_in_reading_order.md
- symbol_builtin_encoding.md
- pdf-inspector
- pdf-inspector-napi
- pdf-inspector-wasm
- pdf-inspector

## God Nodes (most connected - your core abstractions)
1. `TextItem` - 400 edges
2. `PdfError` - 90 edges
3. `make_merge_item()` - 84 edges
4. `TextLine` - 75 edges
5. `extract_page_text_items_with_options()` - 72 edges
6. `StructRole` - 68 edges
7. `Table` - 62 edges
8. `ToUnicodeCMap` - 58 edges
9. `merge_text_items()` - 57 edges
10. `mark_underlined_items()` - 57 edges

## Surprising Connections (you probably didn't know these)
- `test_group_into_lines_empty()` --calls--> `group_into_lines()`  [INFERRED]
  tests/integration_tests.rs → src/extractor/layout.rs
- `test_markdown_from_lines_empty()` --calls--> `to_markdown_from_lines()`  [INFERRED]
  tests/integration_tests.rs → src/markdown/convert.rs
- `decode_name_escapes()` --calls--> `hex()`  [INFERRED]
  src/detector/content_mask.rs → examples/rtl_fixtures.rs
- `test_detect_pdf_type_nonexistent_file()` --calls--> `detect_pdf_type()`  [INFERRED]
  tests/integration_tests.rs → src/detector.rs
- `test_detect_pdf_type_repairs_container_from_path()` --calls--> `detect_pdf_type()`  [INFERRED]
  tests/integration_tests.rs → src/detector.rs

## Import Cycles
- 1-file cycle: `src/lib.rs -> src/lib.rs`
- 1-file cycle: `src/bin/detect_pdf.rs -> src/bin/detect_pdf.rs`
- 1-file cycle: `src/bin/pdf2md.rs -> src/bin/pdf2md.rs`
- 1-file cycle: `src/types.rs -> src/types.rs`
- 1-file cycle: `src/glyph_names.rs -> src/glyph_names.rs`
- 1-file cycle: `src/markdown/analysis.rs -> src/markdown/analysis.rs`
- 2-file cycle: `src/lib.rs -> src/math/mod.rs -> src/lib.rs`
- 2-file cycle: `src/lib.rs -> src/text_quality.rs -> src/lib.rs`
- 2-file cycle: `src/lib.rs -> src/tounicode.rs -> src/lib.rs`
- 2-file cycle: `src/detector.rs -> src/detector/content_scan.rs -> src/detector.rs`
- 2-file cycle: `src/detector.rs -> src/lib.rs -> src/detector.rs`
- 2-file cycle: `src/extractor/mod.rs -> src/extractor/page_box.rs -> src/extractor/mod.rs`
- 2-file cycle: `src/extractor/mod.rs -> src/extractor/scripts.rs -> src/extractor/mod.rs`
- 2-file cycle: `src/extractor/mod.rs -> src/extractor/xobjects.rs -> src/extractor/mod.rs`
- 2-file cycle: `src/extractor/mod.rs -> src/lib.rs -> src/extractor/mod.rs`
- 2-file cycle: `src/vision/contracts.rs -> src/vision/mod.rs -> src/vision/contracts.rs`
- 2-file cycle: `src/extractor/content_stream.rs -> src/extractor/mod.rs -> src/extractor/content_stream.rs`
- 2-file cycle: `src/extractor/content_stream.rs -> src/extractor/xobjects.rs -> src/extractor/content_stream.rs`
- 2-file cycle: `src/extractor/fonts.rs -> src/extractor/mod.rs -> src/extractor/fonts.rs`
- 2-file cycle: `src/text_utils.rs -> src/types.rs -> src/text_utils.rs`

## Communities (251 total, 33 thin omitted)

### Community 0 - "integration_tests.rs"
Cohesion: 0.02
Nodes (107): to_markdown(), a_control_destination_under_an_unreadable_differences_name_is_marked(), assert_not_a_pdf(), assert_rtl_fixture_lines(), assert_snapshot(), base_encoding_applies_without_differences(), CID_CMAP_HEAD, CID_CMAP_TAIL (+99 more)

### Community 1 - "src/lib.rs"
Cohesion: 0.03
Nodes (135): accessory_building_rejects_prose_in_frame(), add_repair_candidate(), append_missing_eof_marker(), boundary_at_25_percent_floor(), boundary_at_density_floor(), CAESAR_PROSE, caesar_shift(), captured_only_a_fragment() (+127 more)

### Community 2 - "extractor/mod.rs"
Cohesion: 0.04
Nodes (123): read_bold_from_weight(), filter_markdown_page_numbers(), group_into_lines(), group_into_lines_preserving_all_text(), group_prefiltered_items_into_lines_with_thresholds_and_charts(), a_longer_run_without_advance_is_hidden_text_not_a_sign(), a_sign_deep_behind_the_pen_stays_with_its_glyph(), a_sign_on_a_right_to_left_line_follows_its_letter_in_the_reading() (+115 more)

### Community 3 - "content_stream.rs"
Cohesion: 0.04
Nodes (112): a_form_inherits_the_pages_fill_for_the_storage_vote(), a_forms_clip_only_text_under_the_pages_white_fill_stays_hidden(), a_forms_stroked_text_under_the_pages_white_fill_stays_visible(), a_white_fill_does_not_hide_stroked_runs_from_the_vote(), actual_text_item_uses_glyph_rise(), actual_text_on_a_width_less_font_is_estimated_from_painted_glyphs(), actual_text_on_rotated_run_gets_tall_box(), actual_text_shown_with_quote_op_uses_moved_risen_baseline() (+104 more)

### Community 4 - "detector.rs"
Cohesion: 0.05
Nodes (96): a_simple_fonts_cmap_declared_two_bytes_wide_decodes_one_byte_per_code(), a_tounicode_cmap_over_the_stream_bound_is_not_read(), analyze_page_content(), analyze_page_images(), CID_TEXT_LINES, cid_text_over_vector_art(), cid_text_with_a_working_tounicode_is_not_vector_text(), CidTextLayout (+88 more)

### Community 5 - "fusion.rs"
Cohesion: 0.06
Nodes (88): PageMarkdown, adaptive_fallback_fuses_native_header_with_scanned_body(), adaptive_fallback_fuses_short_novel_ocr_content(), adaptive_fallback_keeps_native_text_when_ocr_is_weak(), adaptive_fallback_prefers_exact_native_text_over_duplicate_ocr(), adaptive_fallback_recommends_hosted_for_high_confidence_garbage_ocr(), assess_native_candidate(), assess_text_candidate() (+80 more)

### Community 6 - "markdown/mod.rs"
Cohesion: 0.05
Nodes (95): suppress_table_underlines(), compute_layout_complexity(), compute_layout_complexity_with_chart_regions(), dense_chart_panel_is_not_reported_as_a_table(), has_vertical_rules(), infer_ascending_edges(), infer_descending_edges(), inferred_grid_edges() (+87 more)

### Community 7 - "underline.rs"
Cohesion: 0.07
Nodes (89): baseline_and_up(), baseline_rule_marks_underline_not_strikeout(), broad_fill_behind_text_does_not_block_strikeout(), cell_rect(), chart_rule_ending_inside_short_label_is_not_a_strikeout(), connected_diagram_segment_is_not_a_strikeout(), connected_filled_rect_is_not_a_strikeout(), discard_repeated_ruling_rules() (+81 more)

### Community 8 - "detect_rects.rs"
Cohesion: 0.04
Nodes (85): forecast_table_chart_six_cols(), chart_bars_produce_region_not_table(), chart_rects(), CLUSTER_GRID_CELL, cluster_rects(), COMPETING_TABLE_MIN_ROWS, detect_tables_from_rects(), DOMINANT_PAGE_BACKGROUND_MIN_REPETITIONS (+77 more)

### Community 9 - "layout.rs"
Cohesion: 0.06
Nodes (87): ADJACENT_PAGE_MIN_CONTENT_WIDTH_EM, all_non_finite_coordinates_yield_no_columns(), banded_layout_keeps_bands_apart_across_separator(), banded_layout_merge_anchors_on_founding_band(), banded_layout_merges_across_gap_holding_figure_placeholder(), banded_layout_merges_matching_bands_across_empty_gap(), banded_layout_orders_mismatched_band_sequentially(), banded_layout_rejects_creeping_drift() (+79 more)

### Community 10 - "pipeline.rs"
Cohesion: 0.04
Nodes (71): OCR_REASON_VECTOR_TEXT, test_cid_garbage_detection(), test_garbage_text_detection(), is_cid_garbage(), is_garbage_text(), assemble_document_markdown(), auto_mode_does_not_load_pdfium_or_models_for_clean_pdf(), cache_path_is_stable_when_a_relative_directory_is_created() (+63 more)

### Community 11 - "oar.rs"
Cohesion: 0.04
Nodes (53): FormBytesBudget, ModelArtifactKind, CharacterDictionary, Layout, TextDetection, TextRecognition, ModelPaths, bounding_box_to_quad() (+45 more)

### Community 12 - "types.rs"
Cohesion: 0.06
Nodes (73): cell(), cell_fragment(), footnote_marker_after_number_stays_a_separate_span(), has_letter_script_span(), has_script_markup(), is_marker_content(), join_cell_items(), join_cell_items_spacing_uses_the_last_nonempty_item() (+65 more)

### Community 13 - "bidi.rs"
Cohesion: 0.06
Nodes (68): a_dash_between_digits_stays_inside_the_number_after_arabic(), a_vowel_sign_shown_apart_follows_its_letter_in_the_reading(), analysis_sequence(), AnalysisChar, ARABIC_INDIC_DIGITS, ARABIC_LETTERS, ARABIC_MARKS, arabic_with_arabic_indic_digits_and_percent() (+60 more)

### Community 14 - "text_utils.rs"
Cohesion: 0.05
Nodes (76): item_font_name(), item_font_name_prefers_family_over_resource_tag(), name_style_outranks_the_flags_as_the_bold_source(), test_bold_italic_detection(), test_ltr_unaffected(), test_rtl_line_sorting(), actual_text_is_turned_into_display_order_on_visual_pages(), bold_font_reads_the_weight_parsers_style_words_and_abbreviations() (+68 more)

### Community 15 - "models.rs"
Cohesion: 0.06
Nodes (48): cache_io_failures_do_not_trigger_downloads(), concurrent_installs_converge_on_one_verified_file(), concurrent_resolve_downloads_once_under_the_artifact_lock(), copy_and_hash(), create_temporary_file(), digest_hex(), DigestWriter, explicit_override_is_verified_without_copying() (+40 more)

### Community 16 - "test.mjs"
Cohesion: 0.03
Nodes (66): allPages, asyncResultPromise, classified, cropFixture, cropItems, detected, faces, facesAt700 (+58 more)

### Community 17 - "content_scan_tests.rs"
Cohesion: 0.07
Nodes (65): a_form_past_the_budget_is_refused_before_it_is_decoded(), form_content_past_the_byte_budget_leaves_the_page_unflagged(), resource_stream_mut(), a_draw_off_the_page_or_clipped_away_reveals_nothing(), clip_only_text_is_placed_by_the_text_operators(), clip_only_text_objects_past_the_cap_are_judged_together(), clip_only_text_painted_through_is_visible(), clip_only_text_shows_only_where_paint_lands_on_it() (+57 more)

### Community 18 - "tables/mod.rs"
Cohesion: 0.07
Nodes (71): group(), append_key_value_text(), canonical_roman_value(), column_table_leaves_out_a_vertical_run_across_rows(), compact_key_value_scalar(), compact_marker_value(), crosses_other_rows(), financial_value_splits_retain_source_rewrite_evidence() (+63 more)

### Community 19 - "postprocess.rs"
Cohesion: 0.05
Nodes (69): accented_words_join(), both_fragments_being_words_keeps_the_hyphen(), chained_breaks_join_stepwise_with_evidence(), clean_markdown(), code_block_identifiers_are_not_vocabulary_evidence(), collapse_consecutive_spaces(), collapse_dot_leaders(), compact_profile_collapses_dot_leaders() (+61 more)

### Community 20 - "extract_page_text_items_with_options"
Cohesion: 0.06
Nodes (50): ActualTextBounds, correct_rotated_page(), estimated_string_advance_ts(), extract_page_text_items_with_options(), image_placeholders_keep_zero_rotation_on_rotated_pages(), PendingSpace, RotationVotes, shown_glyph_count() (+42 more)

### Community 21 - "detect_heuristic.rs"
Cohesion: 0.07
Nodes (68): adjacent_revised_fragments_preserve_live_table_cells(), body_font_redline_deletions_do_not_create_a_table(), body_font_table_with_one_deletion_is_still_detected(), body_item(), cell_has_trailing_leader(), cell_is_inline_leader(), content_width(), detect_tables() (+60 more)

### Community 22 - "detect_lines.rs"
Cohesion: 0.10
Nodes (69): broad_frame_does_not_merge_distant_dense_grids(), dense_chart_grids_are_co_located(), DENSE_CHART_LABEL_PAD, DENSE_CHART_MAX_SHARED_PANEL_GRIDS, DENSE_CHART_MIN_VERTICAL_EDGES, dense_vector_grid_expands_to_enclosing_chart_panel(), detect_dense_line_chart_regions(), detect_tables_from_lines() (+61 more)

### Community 23 - "display_frame.rs"
Cohesion: 0.07
Nodes (43): display_rects_come_back_to_the_sheet_rect_of_the_same_box(), DisplayPage, doc_with_rotate(), document_items_follow_their_own_page(), document_items_to_display_frame(), every_turn_and_rotate_pair_unturns_then_turns_with_the_page(), geometry(), indirect_rotate_is_resolved() (+35 more)

### Community 24 - "vision/mod.rs"
Cohesion: 0.06
Nodes (45): ImagePoint, ImageQuad, ModelDownloadPolicy, IfMissing, Offline, ModelIdentity, ocr_defaults_never_enable_recognition(), OcrEngine (+37 more)

### Community 25 - "extract_text_with_positions_mem"
Cohesion: 0.06
Nodes (67): extract_text_with_positions_and_rotations_mem(), extract_text_with_positions_mem(), widen_degenerate_form_bboxes_mem(), assert_close(), assert_same_geometry(), clip_provenance_does_not_guess_form_or_actual_text_boundaries(), clip_rounding_gaps_and_rotated_page_frames_keep_existing_output(), clip_sidecar_stays_aligned_across_skipped_text_and_graphics_restore() (+59 more)

### Community 26 - "xobjects.rs"
Cohesion: 0.09
Nodes (58): acyclic_form_dag_stops_at_invocation_budget(), acyclic_form_dag_within_budget_keeps_all_leaves(), an_xobject_in_between_drops_the_word_gap_candidate(), char_spacing_inside_form_widens_advance(), character_spacing_word_gaps_inside_form_read_as_word_spaces(), collect_xobjects_from_dict(), doc_with_form_content(), doc_with_page_and_forms() (+50 more)

### Community 27 - "word_gaps.rs"
Cohesion: 0.08
Nodes (57): get_operand_bytes(), get_number(), is_spaceless_cjk(), test_is_rtl_char(), a_decoder_that_reads_the_whole_string_keeps_its_item(), a_dependent_sign_is_one_or_two_glyphs_of_listed_zero_width(), a_next_run_that_takes_the_spacing_back_spaces_the_candidate(), a_short_string_with_word_gap_spacing_is_a_candidate() (+49 more)

### Community 28 - "PdfError"
Cohesion: 0.08
Nodes (55): TextExtractionOptions, DocumentExtraction, extract_page_text_items_in_page_box(), extract_page_text_items_in_page_box_with_options(), extract_positioned_text_for_document_analysis(), extract_positioned_text_from_doc(), extract_positioned_text_from_doc_in_page_box(), extract_positioned_text_impl() (+47 more)

### Community 29 - "extract_tables_with_structure_cells_mem"
Cohesion: 0.07
Nodes (58): build_tsr_row_expansion(), clockwise_frame_region_bounds_follow_the_turned_page(), cluster_tsr_cell_text_lines(), collect_items_in_tsr_cell(), collect_text_from_matched_items(), collect_text_in_region(), collect_text_in_region_in_frame(), collect_text_in_region_with_options() (+50 more)

### Community 30 - "xref_repair.rs"
Cohesion: 0.07
Nodes (59): looks_like_xref_subsection_header(), a_pointer_at_an_object_header_stops_the_search(), a_pointer_at_the_xref_keyword_stops_the_search(), a_pointer_into_a_long_whitespace_run_stops_in_constant_time(), a_pointer_into_plain_junk_falls_back_to_the_earlier_pointer(), an_object_header_with_a_long_gap_is_undecidable_and_stops_the_search(), bogus_pointers_do_not_starve_the_valid_one(), ChainBudget (+51 more)

### Community 31 - "structured.rs"
Cohesion: 0.06
Nodes (51): annotation_page_map(), deep_acyclic_kids_chain_does_not_overflow_stack(), duplicate_and_invalid_kids_entries_stop_at_budget(), extract_form_fields(), extract_link_uri(), extract_page_links(), FieldWalkBudget, kids_mutual_cycle_terminates() (+43 more)

### Community 32 - "extract_pages_markdown_mem"
Cohesion: 0.06
Nodes (59): detect_pdf_type(), detect_pdf_type_mem(), detect_pdf_type_mem_with_config(), detect_pdf_type_with_config(), PdfTypeResult, test_epever_vector_text_detection(), extract_pages_markdown_mem(), process_pdf_mem() (+51 more)

### Community 33 - "fonts.rs"
Cohesion: 0.06
Nodes (51): a_cmap_that_reads_less_than_half_of_a_string_records_its_reading(), a_later_numbered_name_takes_a_code_from_an_earlier_character(), a_single_byte_cmap_that_reads_none_of_a_string_counts_each_byte_as_a_code(), a_single_byte_cmap_that_reads_part_of_a_string_counts_the_rest_as_unmapped(), a_string_of_mostly_control_destinations_reads_as_the_letter_and_the_markers(), an_odd_length_string_none_of_whose_bytes_reads_counts_them_once(), an_odd_length_string_read_byte_by_byte_through_a_two_byte_cmap_counts_its_bytes(), an_odd_length_string_read_cleanly_two_bytes_at_a_time_counts_that_reading() (+43 more)

### Community 34 - "convert.rs"
Cohesion: 0.11
Nodes (54): compute_paragraph_threshold(), is_caption_line(), chart_page_blocks_follow_zone_and_column_stream(), chart_stream_position(), ChartProseOrder, compare_positioned_blocks(), detect_overused_struct_heading_levels(), find_isolated_lines() (+46 more)

### Community 35 - "tounicode.rs"
Cohesion: 0.06
Nodes (49): a_cid_to_gid_map_keeps_a_control_destination_under_its_new_key(), a_cmap_without_control_destinations_reads_as_before(), a_control_destination_is_a_miss_not_text(), a_program_over_the_bound_is_left_to_the_readers_without_one(), a_range_member_that_resolves_to_a_control_is_a_miss(), a_single_byte_control_destination_reads_as_the_marker_too(), a_string_of_mostly_control_destinations_keeps_its_markers(), an_all_nul_destination_is_a_control_destination() (+41 more)

### Community 36 - "TextItem"
Cohesion: 0.08
Nodes (49): filter_markdown_page_numbers_with_removed_pages(), group_into_lines_with_thresholds(), group_into_lines_with_thresholds_and_charts(), group_into_lines_with_thresholds_and_regions(), group_into_lines_with_thresholds_and_regions_impl(), group_prefiltered_items_into_lines_with_thresholds_and_regions(), page_number_removal_mask(), page_number_value() (+41 more)

### Community 37 - "scripts.rs"
Cohesion: 0.09
Nodes (54): a_sign_set_a_size_above_its_digits_keeps_the_run_a_script(), apply_script_runs(), bullet_glyph_is_not_a_script(), detect_script_runs(), drop_cap_body_text_is_not_a_script(), fusable_anchor_edge(), fusion_spans_the_union_of_word_and_marker(), is_script_glyph_text() (+46 more)

### Community 38 - "python.rs"
Cohesion: 0.08
Nodes (39): build_ocr_options(), classify_pdf(), classify_pdf_bytes(), convert_structure_elements(), DEFAULT_BOLD_WEIGHT_THRESHOLD, detect_pdf(), detect_pdf_bytes(), extract_pages_markdown() (+31 more)

### Community 39 - "pdfium.rs"
Cohesion: 0.06
Nodes (36): bgr_conversion_skips_row_padding(), bgr_pixels_are_converted_to_rgb_in_place(), bgr_to_rgb_in_place(), coordinates_that_overflow_f32_are_discarded(), invalid_character_geometry_splits_text_runs(), malformed_bgr_buffers_return_errors(), page_char(), PdfiumRenderer (+28 more)

### Community 40 - "StructRole"
Cohesion: 0.04
Nodes (50): StructRole, Annot, Art, BibEntry, BlockQuote, Caption, Code, Div (+42 more)

### Community 41 - "text_paint.rs"
Cohesion: 0.10
Nodes (36): Color, ColorSpace, Cmyk, Gray, Icc, Indexed, Rgb, default_paint_is_black_fill_and_stroke_in_mode_zero() (+28 more)

### Community 42 - "Document"
Cohesion: 0.12
Nodes (32): a_w_entry_whose_width_is_no_number_covers_its_cids_without_a_width(), blank_cid_glyph_spaces(), build_cmap_entry_from_stream(), build_cmap_from_cid_system_info(), build_fallback_cmap_for_simple(), build_fallback_cmap_for_type0(), build_fallback_tounicode_from_encoding(), cid_advance() (+24 more)

### Community 43 - "format.rs"
Cohesion: 0.08
Nodes (49): alpha_word_count(), clean_table_cells(), complete_data_table_requires_header_body_and_two_columns(), ends_like_incomplete_phrase(), format_toc_as_list(), is_complete_data_table(), is_dots_only(), is_footnote_row() (+41 more)

### Community 44 - "Document"
Cohesion: 0.10
Nodes (47): Document, add_embedded_type1_font(), add_identity_h_subset_font(), add_identity_h_subset_font_with_program(), add_page(), add_type0_font_with_tounicode_cmap(), add_type0_font_with_tounicode_ranges(), cid_widths() (+39 more)

### Community 45 - "wasm/src/lib.rs"
Cohesion: 0.08
Nodes (34): FontCMapGaps, ProcessMode, Analyze, DetectOnly, Full, LayoutComplexity, build_options(), classifies_and_extracts_plain_text() (+26 more)

### Community 46 - "RenderedPage"
Cohesion: 0.08
Nodes (18): region_has_document_like_ink(), rendered_gray_page(), requires_document_like_ink_rows(), DEFAULT_MAX_OUTPUT_BYTES, DEFAULT_RENDER_DPI, PagePoint, PageTransform, rendered_page_accepts_padding_and_validates_length() (+10 more)

### Community 47 - "overlong_numerals.rs"
Cohesion: 0.12
Nodes (39): a_form_that_parses_and_stream_data_are_left_alone(), a_form_whose_subtype_is_indirect_is_still_a_form(), a_nested_dictionarys_key_is_not_the_forms(), a_referenced_box_in_an_object_stream_is_recovered_into_the_document(), array_range(), assemble(), bbox_value(), BBoxValue (+31 more)

### Community 48 - "extract_text_from_operand"
Cohesion: 0.09
Nodes (38): a_font_whose_names_all_read_as_nothing_keeps_the_single_byte_fallback(), a_font_with_an_empty_base_font_name_reports_under_its_resource_name(), a_named_but_unmapped_code_reads_as_nothing(), a_simple_fonts_cmap_that_cannot_read_a_string_records_no_gap(), a_string_of_named_but_unmapped_codes_reads_as_nothing_without_a_base(), an_odd_length_string_reads_a_control_destination_through_the_other_cmaps(), an_odd_length_string_reads_the_bytes_its_fallback_cmap_has_as_covered(), an_unreadable_differences_name_marks_a_control_destination_before_the_fallback_reads_it() (+30 more)

### Community 49 - "heading.rs"
Cohesion: 0.10
Nodes (45): bold_heading_level(), line_is_mostly_bold(), starts_with_bullet_marker(), BASELINE_PEER_TOLERANCE, body_size_numbered_instructions_are_not_promoted(), Candidate, classify_heading_sequences(), coherent_numbered_hierarchy_is_promoted() (+37 more)

### Community 50 - "Document"
Cohesion: 0.14
Nodes (39): a_code_named_twice_keeps_its_last_name_in_text_and_width(), a_numbered_name_the_program_reads_as_letters_decodes_and_measures_so(), a_program_whose_names_read_nothing_leaves_its_notdef_codes_as_they_read(), a_sequence_of_many_letters_saturates_its_width(), apply_program_encoding(), base14_fallback_widths(), BaseEncoding, blank_glyph_codes() (+31 more)

### Community 51 - "ContentScanState<'a>"
Cohesion: 0.10
Nodes (9): box_under(), multiply(), Reach, Anywhere, Nowhere, Within, UserBox, ContentScanState<'a> (+1 more)

### Community 52 - "text_quality.rs"
Cohesion: 0.09
Nodes (33): add_ocr_reason(), merge_ocr_reasons(), OCR_REASON_SUSPECTED_GARBLED_TEXT, test_region_text_quality_is_scoped_to_matched_items(), test_text_item_on_page(), test_text_quality_allows_clean_multilingual_and_latin1_text(), test_text_quality_allows_formula_replacement_on_clean_page(), test_text_quality_allows_isolated_replacement_character() (+25 more)

### Community 53 - "publish"
Cohesion: 0.06
Nodes (39): if, name, outputs, runs-on, steps, env, CARGO_REGISTRY_TOKEN, CARGO_TERM_COLOR (+31 more)

### Community 54 - "MarkdownOptions"
Cohesion: 0.10
Nodes (26): DetectionConfig, detect_pdf(), detect_pdf_mem(), font_cmap_gaps(), page_ocr_reasons_vec(), PageOcrReasons, PdfOptions, PdfProcessResult (+18 more)

### Community 55 - "extract_tables_in_regions_mem"
Cohesion: 0.07
Nodes (39): extract_tables_in_regions_mem(), extract_tables_with_structure_auto_mem(), extract_tables_with_structure_mem(), TableExtractionResult, poly(), synthetic_dense_table_pdf(), synthetic_vector_grid_pdf(), synthetic_vector_grid_pdf_with_crop_box() (+31 more)

### Community 56 - "grid.rs"
Cohesion: 0.11
Nodes (38): find_column_boundaries(), find_column_index(), find_row_boundaries(), find_row_index(), is_numeric_text(), make_item(), merge_numeric_adjacent_clusters(), recover_header_row() (+30 more)

### Community 57 - "bench_opendataloader.py"
Cohesion: 0.13
Nodes (15): _arguments(), compare_evaluations(), _documents(), evaluate_gates(), _finite_float(), main(), _non_negative_float(), _non_negative_int() (+7 more)

### Community 58 - "analysis.rs"
Cohesion: 0.11
Nodes (36): bold_fallback_skipped_when_real_tiers_exist(), bold_fallback_tiers_when_nothing_clears_ratio_gate(), calculate_font_stats(), compute_heading_tiers(), correct_base_size(), correct_base_size_adopts_dominant_promoted_size(), correct_base_size_handles_narrow_wrapped_body(), correct_base_size_keeps_ordinary_documents() (+28 more)

### Community 59 - "package.json"
Cohesion: 0.06
Nodes (37): bin, pdf-inspector, description, devDependencies, @napi-rs/cli@^3.4.1, files, homepage, keywords (+29 more)

### Community 60 - "make_item"
Cohesion: 0.09
Nodes (38): assign_items_to_grid(), collapse_multiline_description_rows(), detect_direct_rect_table(), detect_row_stripe_table_from_cell_rects(), detect_stacked_box_table(), detect_table_from_rect_group(), GridResult, Failed (+30 more)

### Community 61 - "base14.rs"
Cohesion: 0.07
Nodes (34): ALL_TABLES, base14_char_width(), base14_table(), builtin_encoding_resolves_symbol_and_zapf_codes(), builtin_symbol_encoding(), COURIER, COURIER_BOLD, COURIER_BOLDOBLIQUE (+26 more)

### Community 62 - "ToUnicodeCMap"
Cohesion: 0.10
Nodes (18): CidDecode, a_cmap_entry_reads_as_its_ligature_through_a_program(), build_cmap_with_cid_to_gid_map(), CidDecodeStats, CidDecoding, cmap_chars_reading_as(), cmap_keyed_by_cid_is_told_from_one_keyed_by_glyph_index(), cmap_keyed_by_glyph_index() (+10 more)

### Community 63 - "furniture.rs"
Cohesion: 0.17
Nodes (35): band_removal_spares_structural_sibling(), body_page(), coalesced_band(), edge_furniture_keeps_diagram_label_row(), edge_furniture_keeps_display_title(), edge_furniture_keeps_footnote_block(), edge_furniture_keeps_numeric_table_row(), edge_furniture_keeps_paren_letter_marker() (+27 more)

### Community 64 - "latex.rs"
Cohesion: 0.12
Nodes (32): G, accent(), an_accent_sits_on_the_glyph_under_it(), ATOM, BIG_OPS, dots_and_negations_are_rewritten(), ends_with_command(), flush_word() (+24 more)

### Community 65 - ".new"
Cohesion: 0.09
Nodes (31): a_passthrough_cmap_has_no_gap_table(), a_range_sweeping_through_the_control_block_is_no_defect_the_repair_chases(), a_repair_reads_the_fallback_first_and_the_program_for_what_it_lacks(), a_repair_refreshes_the_gaps_the_entries_read(), a_single_byte_cmap_reads_no_gaps(), a_string_more_than_half_unmapped_still_fails(), build_simple_cmap_from_truetype(), cmap_entry() (+23 more)

### Community 66 - "Output"
Cohesion: 0.10
Nodes (17): classify_pdf_async(), ClassifyPdfTask, extract_pages_markdown_async(), extract_text_with_positions_impl(), ExtractPagesMarkdownTask, ExtractTextWithPositionsTask, OcrMode, Auto (+9 more)

### Community 67 - "stale_cmap_tests.rs"
Cohesion: 0.15
Nodes (32): a_current_cmap_wider_than_the_fonts_use_is_left_alone(), a_grapheme_joiner_of_the_documents_own_survives_the_read_back(), a_nameless_glyph_reads_as_nothing_only_under_a_proven_stale_cmap(), a_stale_cmap_sharing_one_slot_with_the_font_is_repaired_where_the_name_contradicts_it(), cff_index(), DIFFERENCES, first_text(), font_doc() (+24 more)

### Community 68 - "extract_tables_in_regions_mem_with_options"
Cohesion: 0.09
Nodes (26): rotate_underline_graphics(), PositionFrame, Display, Sheet, PageRotation, Ccw, Cw, Upright (+18 more)

### Community 69 - "Table"
Cohesion: 0.15
Nodes (33): AnchoredRow, build_dense_row_anchor_table(), build_independent_segment_grid_tables(), build_open_edge_grid_table_for_rules(), build_open_edge_grid_tables(), build_stacked_token_table(), build_text_anchor_table(), collect_anchored_rows() (+25 more)

### Community 70 - "clip_boundaries.rs"
Cohesion: 0.12
Nodes (23): apply(), Clip, CLIP, Rect, Unbounded, Unknown, clip_waits_for_path_end_and_intersects_nested_rectangles(), ClipRect (+15 more)

### Community 71 - "content_scan.rs"
Cohesion: 0.13
Nodes (22): ClipText, TextPosition, CLIP_TEXT_ENTRIES_MAX, ContentCounts, ContentScanState, COVERAGE_GRID, COVERING_IMAGE_MIN_PAGE_FRACTION, executed_form_bytes_budget() (+14 more)

### Community 72 - "pdf2md.rs"
Cohesion: 0.14
Nodes (29): argument_value(), document_info_json_names_every_entry_and_escapes_it(), exit_ocr_error(), extract_items_json(), float_argument(), format_cmap_gaps(), format_color(), format_document_info() (+21 more)

### Community 73 - "blank_glyph_tests.rs"
Cohesion: 0.14
Nodes (28): all_blank_font_counts_every_mapped_code(), all_blank_fonts_are_an_invisible_layer_and_stay_untouched(), bidi_and_math_invisible_labels_keep_their_label(), blank_glyph_at_a_control_destination_reads_as_a_space(), blank_glyph_labelled_as_a_tab_reads_as_a_word_space(), blank_glyph_labelled_as_invisible_formatting_is_not_a_space(), blank_glyph_reads_as_space_despite_stale_tounicode(), blank_glyph_reads_as_space_without_tounicode() (+20 more)

### Community 74 - "math_glyphs.rs"
Cohesion: 0.15
Nodes (21): strip_pdf_comments(), test_strip_pdf_comments(), test_strip_pdf_comments_escaped_parens(), build_font_kinds(), FontContext, FontContext<'a>, Form, GraphicsState (+13 more)

### Community 75 - "is_pdf_whitespace"
Cohesion: 0.13
Nodes (29): collect_text_chars_before(), ColourSpaceComponents, decode_name_escapes(), device_colour_space_components(), ei_at(), ends_token(), header_tokens(), HeaderToken (+21 more)

### Community 76 - "decode_page_font_string"
Cohesion: 0.12
Nodes (29): a_cid_past_the_cid_to_gid_map_has_no_blank_glyph_to_read_as_a_space(), a_cid_past_the_programs_glyph_count_has_no_blank_glyph_to_read_as_a_space(), a_control_destination_code_reads_as_the_marker_not_the_byte(), a_control_destination_code_reads_through_an_encoding_declared_by_an_indirect_name(), a_control_destination_code_reads_through_its_differences_name(), a_control_destination_code_reads_through_the_dictionarys_base_encoding(), a_control_destination_code_reads_through_the_encoding_the_font_declares(), a_control_destination_code_reads_through_the_programs_glyph_name() (+21 more)

### Community 77 - "merge_text_items_with_clips"
Cohesion: 0.10
Nodes (28): accent_beside_a_replacement_text_run_is_not_composed(), baseline_tolerance(), effective_merge_width(), first_text_char(), FragmentLine, glyph_fragments(), has_phrase_continuation_shape(), inside_advance() (+20 more)

### Community 78 - "catch_panic"
Cohesion: 0.17
Nodes (26): catch_panic(), detect_vector_grid_in_region(), extract_math_latex_in_regions(), extract_structure_elements(), extract_tables_in_regions(), extract_tables_with_structure(), extract_tables_with_structure_auto(), extract_tables_with_structure_cells() (+18 more)

### Community 79 - "PdfWriter"
Cohesion: 0.14
Nodes (8): build_pdf(), content_stream(), font_objects(), pdf_escape(), PdfWriter, to_unicode_cmap(), widths_array(), FixtureScriptTests

### Community 80 - "make_text_item"
Cohesion: 0.10
Nodes (28): to_markdown_from_items(), make_text_item(), make_text_item_with_font(), test_collect_text_in_region_keeps_partial_overlap_items(), test_collect_text_in_region_uses_rtl_sorting(), test_group_into_lines_different_lines(), test_group_into_lines_multiple_pages(), test_group_into_lines_same_line() (+20 more)

### Community 81 - "detect_pdf.rs"
Cohesion: 0.15
Nodes (19): args(), DetectArgs, document_info_json_names_every_entry_in_order(), format_cmap_gaps(), format_detector_ocr_reasons(), format_document_info(), format_ocr_reasons_by_page(), json_escape() (+11 more)

### Community 82 - "pages.yml"
Cohesion: 0.07
Nodes (26): concurrency, cancel-in-progress, group, environment, name, runs-on, steps, name (+18 more)

### Community 83 - "version.py"
Cohesion: 0.18
Nodes (13): VersionTests, _bun_versions(), check_versions(), main(), _node_versions(), _package_block(), package_versions(), _read_lock_version() (+5 more)

### Community 84 - "content_decode.rs"
Cohesion: 0.17
Nodes (25): assert_count_does_not_undercount(), content_exceeds_operation_limit(), count_content_operators(), decode_content_bounded(), decode_is_skipped_when_operator_cap_is_exceeded(), edge_streams_do_not_undercount_vs_lopdf(), inline_image_counts_as_one_operator(), inline_image_ei_accepts_pdf_whitespace() (+17 more)

### Community 85 - "type1.rs"
Cohesion: 0.17
Nodes (25): a_fill_loop_that_puts_anything_but_notdef_reads_as_none(), a_pfb_segment_header_is_skipped(), an_encoding_array_names_the_glyph_of_each_code_it_assigns(), an_encoding_key_in_a_nested_dictionary_is_not_the_fonts(), an_entry_in_any_other_form_reads_as_none(), builtin_encoding(), BuiltinEncoding, Custom (+17 more)

### Community 86 - "napi/src/lib.rs"
Cohesion: 0.14
Nodes (21): convert_page_content_source(), extract_pages_markdown(), extract_pages_markdown_impl(), MathRegionLatexJs, OcrModelIdentity, OcrPageProvenance, OcrPageResult, OcrPdfResult (+13 more)

### Community 87 - "content_resources.rs"
Cohesion: 0.19
Nodes (13): colour_space_bound(), colour_space_components(), components_of_colour_space(), coordinate(), decoded_within(), numbers_of(), pattern_type(), resolve_pattern() (+5 more)

### Community 88 - "font_style"
Cohesion: 0.12
Nodes (26): bare_cff_name_weight_outranks_the_descriptor(), bare_cff_with_name(), bold_source_names_the_descriptor_flag_or_the_program(), descriptor_fixed_pitch_flag_is_read_only_as_a_yes(), descriptor_font_weight_is_clamped_to_the_scale(), descriptor_force_bold_flag_sets_bold(), descriptor_italic_angle_sets_italic(), descriptor_italic_flag_bit_sets_italic() (+18 more)

### Community 89 - "extract_text_in_regions_mem"
Cohesion: 0.13
Nodes (26): extract_text_in_regions_mem(), full_page_regions(), make_clipped_text_pdf(), make_pdf_with_custom_text_layer(), make_pdf_with_text_layer(), normalize_words(), test_extract_regions_author_block_superscripts_one_line_per_visual_line(), test_extract_regions_fast_vs_normal_comparison() (+18 more)

### Community 90 - "rtl_fixtures.rs"
Cohesion: 0.13
Nodes (15): add_cid_font(), add_helvetica(), BODY_SIZE, HEADING_SIZE, hebrew_report_lines(), helvetica_width(), LEADING, LEFT_MARGIN (+7 more)

### Community 91 - "probe_backend_evidence.py"
Cohesion: 0.14
Nodes (11): alternate_pages(), _arguments(), compare_documents(), compare_page(), _json_command(), local_pages(), main(), _print_report() (+3 more)

### Community 92 - "horizontal_scale.rs"
Cohesion: 0.33
Nodes (22): actual_text_estimate_accumulates_each_painted_runs_scale(), actual_text_unions_painted_bounds_when_font_sizes_change_sign(), actual_text_unions_painted_bounds_when_horizontal_scales_change_sign(), actual_text_uses_the_scale_at_the_painted_runs_not_at_emc(), actual_text_zero_scale_does_not_vote_for_a_reflection(), actual_text_zero_scale_strokes_keep_their_vertical_reflection(), close(), find() (+14 more)

### Community 93 - "tounicode_mac_order_tests.rs"
Cohesion: 0.25
Nodes (22): build_cmap_from_mac_glyph_order(), a_blank_glyph_past_the_order_reads_as_a_space(), arial_like(), cmapless_truetype(), cmapless_truetype_with_blank_records(), core_font(), decode(), identity_h_font_without_cmap_extracts_through_mac_order() (+14 more)

### Community 94 - "make_font_metadata_fixtures.py"
Cohesion: 0.13
Nodes (7): Face, fetch_release(), license_note(), main(), scale_advance(), subset_face(), text_of()

### Community 95 - "structure_tree.rs"
Cohesion: 0.13
Nodes (16): budget_charge_flags_truncation_once_exhausted(), contains_bytes(), cycle_skip_flags_truncation(), exhausted_flags_truncation_after_budget_spent_by_charge(), find_bytes(), fix_bare_struct_names(), insufficient_reservation_stops_the_scan(), MAX_DEPTH (+8 more)

### Community 96 - "fixture_path"
Cohesion: 0.14
Nodes (4): fixture_path(), TestExtractPagesMarkdown, TestExtractStructureElements, TestProcessPdf

### Community 97 - "parse_struct_element_dict"
Cohesion: 0.25
Nodes (14): bare_mcid_charges_node_and_reference(), get_page_ref(), get_text_string(), is_mcr_dict(), is_objr_dict(), leaf_wrappers_reserve_both_units_atomically(), mcr_dict_charges_node_and_reference(), parse_kid() (+6 more)

### Community 98 - "extract_page_text_items"
Cohesion: 0.17
Nodes (18): a_blank_run_of_a_cid_font_keeps_its_cmap_coverage(), a_blank_run_waiting_beside_another_font_keeps_its_own_name(), add_zero_advance_sign_font(), doc_with_fonts(), dvips_type3_text_keeps_its_box_above_the_baseline(), extract_page_text_items(), extract_with_coverage(), invisible_runs_report_their_mode_and_are_extracted_as_before() (+10 more)

### Community 99 - "item"
Cohesion: 0.15
Nodes (20): collect_text_in_region_finds_the_vertical_run_by_its_box(), HeaderFooterItemKey, insufficient_items_skipped(), item(), item_at(), local_pipeline_prefilters_document_wide_repeated_headers(), make_four_column_grid(), matching_geometry_does_not_fire() (+12 more)

### Community 100 - "detect_struct.rs"
Cohesion: 0.24
Nodes (20): StructTable, StructTableCell, StructTableRow, align_positions_to_columns(), align_struct_rows(), basic_struct_table(), detect_tables_from_struct_tree(), does_not_absorb_caption_above_ragged_struct_table() (+12 more)

### Community 101 - "snap_edges"
Cohesion: 0.12
Nodes (21): derive_columns_from_horizontal_segments(), cells_of(), cluster_x_positions(), detect_merged_cluster_table(), detect_row_stripe_table(), dominant_prose_cell_allows_data_table_with_long_note(), dominant_prose_cell_allows_description_column(), dominant_prose_cell_allows_short_tables() (+13 more)

### Community 102 - "candidate"
Cohesion: 0.14
Nodes (20): candidate(), heuristic_substantially_better(), line_row_undercount_can_use_clearly_wider_heuristic(), line_row_undercount_routes_to_ocr_without_wider_heuristic(), MarkdownTableShape, prefers_clean_column_fallback_when_it_recovers_more_rows(), prefers_clean_heuristic_when_substantially_wider_than_vector(), select_table_candidate() (+12 more)

### Community 103 - "detect_table_in_region"
Cohesion: 0.14
Nodes (20): check_column_alignment(), contents_item(), contents_list_keeps_chapter_labels_trailing_markers_and_full_stops(), contents_list_leaves_a_headed_rank_table_to_the_generic_path(), contents_list_needs_page_numbers_on_one_edge_and_enough_of_them(), contents_list_with_author_rows_between_entries_is_a_toc(), detect_contents_list(), detect_table_in_region() (+12 more)

### Community 104 - "make_minimal_text_pdf"
Cohesion: 0.16
Nodes (18): estimate_page_count_from_bytes(), find_bytes(), skip_pdf_whitespace(), add_leading_tab(), make_minimal_text_pdf(), shift_xref_offsets(), test_detect_pdf_type_repairs_container_from_path(), test_detect_vector_grid_in_region_text_pdf_returns_none() (+10 more)

### Community 105 - "form_bbox_repair.rs"
Cohesion: 0.31
Nodes (14): an_indirect_zero_area_box_is_replaced_in_the_form(), bbox_of(), form_with_bbox(), is_form_with_degenerate_bbox(), malformed_boxes_and_other_streams_are_not_touched(), numbers(), page_through_degenerate_form(), serialization_writes_a_decrypted_document_and_skips_an_undecrypted_one() (+6 more)

### Community 106 - "detect_tables_with_page_width"
Cohesion: 0.21
Nodes (15): body_pass_anchor_spares_cells_beside_slightly_larger_labels(), detect_tables_with_page_width(), find_table_regions(), find_table_regions_strict(), has_distinct_rows(), is_heuristic_table_evidence(), is_revised_table_cell(), overlaps_redline_x() (+7 more)

### Community 107 - "build_encoding_cmap_from_font"
Cohesion: 0.18
Nodes (15): assign_encoding_cid(), build_encoding_cmap_from_font(), encoding_cidrange_maps_a_normal_range(), encoding_cidrange_repeated_full_ranges_stay_bounded(), EncodingCMap, hex_to_unicode_scalar(), hex_to_unicode_string(), load_builtin_encoding_cmap() (+7 more)

### Community 108 - "error"
Cohesion: 0.14
Nodes (5): DEFAULT_MODEL_DOWNLOAD_TIMEOUT, HttpModelDownloader, HttpModelDownloadError, ContentLength, Request

### Community 109 - "BoldSource"
Cohesion: 0.13
Nodes (16): BoldSource, FontFlags, FontName, Painted, WeightClass, convert_bold_source(), convert_item_type(), convert_text_item() (+8 more)

### Community 110 - "preprocess.rs"
Cohesion: 0.30
Nodes (15): detect_header_level(), drop_cap_merge_preserves_evidence_from_either_source(), effective_heading_level(), make_bold_line(), make_item(), make_line(), merge_drop_caps(), merge_heading_lines() (+7 more)

### Community 111 - "StructElement"
Cohesion: 0.20
Nodes (11): collect_mcids_recursive(), collect_rows(), collect_tables(), FlatStructElement, flatten_recursive(), MarkedContentRef, StructElement, StructTree (+3 more)

### Community 112 - "parse_binary_cmap"
Cohesion: 0.25
Nodes (10): add_hex(), BinaryCMapStream<'a>, build_cmap_from_builtin_cmap(), bytes_to_unicode_string(), hex_to_u32(), load_builtin_cmap_by_name(), parse_binary_cmap(), parse_binary_cmap_encoding() (+2 more)

### Community 113 - "math_latex.rs"
Cohesion: 0.30
Nodes (15): a_page_set_in_a_text_face_is_not_read(), a_page_whose_text_runs_up_the_sheet_reads_along_it(), a_region_of_undecodable_glyphs_is_not_read(), an_empty_region_reports_no_glyphs(), an_invisible_text_layer_is_not_read(), baselines_and_sizes_become_scripts(), build(), display_frame_reads_rects_on_the_rotated_page() (+7 more)

### Community 114 - "fixture_bytes"
Cohesion: 0.15
Nodes (4): fixture_bytes(), TestExtractText, TestProcessPdfBytes, TestProcessPdfWithOcr

### Community 115 - "symbol_rewrite_evidence.rs"
Cohesion: 0.20
Nodes (8): actual_text_replaces_only_its_own_decoding_evidence(), extract(), pdf(), quote_show_operators_record_evidence_without_changing_line_motion(), records_only_actual_legacy_cleanup_without_changing_text_or_geometry(), region_extraction_keeps_current_text_and_ocr_verdict(), separate_show_operators_preserve_evidence_when_their_items_merge(), tj_evidence_is_local_to_each_emitted_segment()

### Community 116 - "symbolic_font_fixtures.rs"
Cohesion: 0.31
Nodes (11): base_encoding_without_differences(), finish_document(), glyph_names_in_embedded_fonts(), ligature_glyph_names(), literal(), main(), PAGE_HEIGHT, PAGE_WIDTH (+3 more)

### Community 117 - "with"
Cohesion: 0.13
Nodes (15): with, args, command, docker-options, fetch-depth, if-no-files-found, manylinux, merge-multiple (+7 more)

### Community 118 - "math/mod.rs"
Cohesion: 0.25
Nodes (12): MathGlyph, ReadingFrame, font_key(), is_math_font(), extract_math_latex_in_regions_mem(), MathRegionLatex, MAX_UNMAPPED_SHARE, MIN_MATH_FONT_SHARE (+4 more)

### Community 119 - "build_gid_to_unicode"
Cohesion: 0.16
Nodes (11): build_cmap_from_truetype(), build_gid_to_unicode(), cff_cid_to_gid(), cmap_glyph_chars(), embedded_glyph_names_of_several_letters_map_their_glyphs(), glyph_text(), Outlines, Cff (+3 more)

### Community 120 - "with"
Cohesion: 0.14
Nodes (14): with, bun-version, fetch-depth, if-no-files-found, key, name, node-version, path (+6 more)

### Community 121 - "object"
Cohesion: 0.18
Nodes (8): advance_twin(), cid_to_gid_is_identity(), FIRST_WINDOWS_ONLY_SLOT, font_file_follows_mac_order(), MAC_GLYPH_NAMES, standard_order_names(), WINDOWS_GLYPH_NAMES, cid_to_gid_identity_is_absent_or_named()

### Community 122 - "Freon 12"
Cohesion: 0.14
Nodes (13): DuPont Fluorochemicals, Freon 12, H = Enthalpy (kJ/kg), l T-12 SI, Physical Properties, (R-12), (R-12), S = Entropy (kJ/kg.K) (+5 more)

### Community 123 - "build_truetype"
Cohesion: 0.29
Nodes (7): Be, build_truetype(), checksum(), cmap_format4(), Glyph, pad4(), square_glyph()

### Community 124 - "hashmap"
Cohesion: 0.24
Nodes (9): component_names_spell_their_letters(), glyph_name_to_string(), glyph_to_char(), GLYPH_TO_UNICODE, non_ascii_uni_name_does_not_panic(), suffixes_are_dropped_before_the_lookup(), u_hex_parsing(), uni_hex_parsing() (+1 more)

### Community 125 - "test_python.py"
Cohesion: 0.15
Nodes (3): TestDetectPdf, TestPositionedTextWithRotations, TestRotatedRunGeometry

### Community 126 - "make_item_fs"
Cohesion: 0.23
Nodes (13): drop_cap_is_not_a_small_caps_continuation(), is_small_caps_continuation(), lowercase_continuation_is_not_small_caps(), make_item_fs(), ordinal_suffix_after_a_digit_still_merges(), separate_word_is_not_a_small_caps_continuation(), small_caps_merge_does_not_swallow_a_second_column(), small_caps_merge_keeps_word_space_between_same_size_capitals() (+5 more)

### Community 127 - "glyph.rs"
Cohesion: 0.28
Nodes (10): cmex(), cmex_extent(), font_class(), from_math_glyph(), glyph(), glyph_with(), is_extension(), MAPSTO_STEM (+2 more)

### Community 128 - "detect_chart_regions"
Cohesion: 0.38
Nodes (13): detect_chart_regions(), frameless_segmented_chart_with_category_labels_remains_a_chart(), has_chart_bar_signature(), has_external_segmented_bar_labels(), is_chart_bar_cluster(), is_repeated_cell_grid(), padded_numeric_grid_frame_remains_a_table(), repeated_cell_grid_overrides_bar_hypothesis() (+5 more)

### Community 130 - "Changelog"
Cohesion: 0.17
Nodes (11): [1.25.1] - 2026-09-27, [1.25.2] - 2026-09-28, [1.26.1] - 2026-11-15, [1.27.0] - 2026-11-20, [1.27.2] - 2026-12-03, Added, Changelog, Fixed (+3 more)

### Community 131 - "lay_out"
Cohesion: 0.26
Nodes (9): display_order(), EmbeddedFont, font_for(), hex(), is_mark(), lay_out(), Layout, mirror() (+1 more)

### Community 132 - "publish"
Cohesion: 0.18
Nodes (11): jobs, publish, name, permissions, contents, id-token, environment, name (+3 more)

### Community 133 - "build"
Cohesion: 0.17
Nodes (12): if, name, needs, runs-on, strategy, docker-options, runner, target (+4 more)

### Community 134 - "pdf-inspector.mjs"
Cohesion: 0.20
Nodes (8): buffer, die(), opts, parseArgs(), readInput(), require, ../index.js, version

### Community 135 - ".painted"
Cohesion: 0.33
Nodes (8): a_backtrack_past_painted_letters_keeps_its_offsets(), a_negative_font_size_keeps_its_offsets(), a_return_from_a_sign_behind_the_mark_is_no_offset(), a_return_past_the_mark_is_judged_by_its_travel_beyond_it(), a_sign_is_a_sign_wherever_the_spacing_leaves_the_pen(), hidden_text_behind_the_mark_leaves_the_return_as_written(), offsets_with_no_sign_between_them_are_judged_as_written(), PenHighWater

### Community 136 - "classify.rs"
Cohesion: 0.27
Nodes (11): format_list_item(), format_list_item_already_dash(), format_list_item_bullet_inside_bold(), format_list_item_bullet_inside_underline(), format_list_item_plain_bullet(), is_list_item(), is_list_item_with_bullet_space(), is_monospace_font() (+3 more)

### Community 137 - "position_options"
Cohesion: 0.30
Nodes (10): convert_page_rotations(), convert_text_items(), extract_text_with_positions(), extract_text_with_positions_and_rotations(), extract_text_with_positions_and_rotations_bytes(), extract_text_with_positions_bytes(), position_options(), PyPageRotation (+2 more)

### Community 138 - "name"
Cohesion: 0.29
Nodes (11): steps, steps, wasm, steps, name, run, shell, uses (+3 more)

### Community 139 - "publish"
Cohesion: 0.22
Nodes (10): jobs, publish, name, permissions, contents, id-token, name, needs (+2 more)

### Community 140 - "with"
Cohesion: 0.18
Nodes (11): with, fetch-depth, if-no-files-found, name, node-version, path, registry-url, shared-key (+3 more)

### Community 141 - "pdf-inspector"
Cohesion: 0.18
Nodes (11): Architecture, Benchmark, Debugging, Features, How classification works, License, Markdown output, pdf-inspector (+3 more)

### Community 142 - "Document"
Cohesion: 0.35
Nodes (9): count_nodes(), finalize_tagged_doc(), parse_role_map(), resolve_dict(), struct_tree_aliased_dag_respects_node_budget(), struct_tree_mutual_alias_kids_terminates(), struct_tree_self_alias_kids_terminates(), struct_tree_wide_mcid_array_respects_budget() (+1 more)

### Community 143 - "minimal_truetype_subset_with"
Cohesion: 0.24
Nodes (11): a_control_destination_in_a_tounicode_cmap_marks_its_code(), a_string_of_mostly_control_destinations_keeps_its_markers_end_to_end(), an_odd_length_string_no_cmap_reads_counts_its_bytes_once(), make_cid_text_over_vector_art_pdf(), make_embedded_cid_font_pdf(), make_ligature_index_pdf(), make_vector_art_with_caption_pdf(), minimal_truetype_subset() (+3 more)

### Community 144 - "README.md"
Cohesion: 0.20
Nodes (4): Benchmarking against OpenDataLoader, Optional backend evidence probe, Published comparison protocol, Debugging with RUST_LOG

### Community 145 - "Line"
Cohesion: 0.22
Nodes (7): Fixture, Line, Painting, GlyphByGlyph, InvisibleLogicalWords, WordRuns, WordRunsInReadingOrder

### Community 146 - "ci.yml"
Cohesion: 0.20
Nodes (9): concurrency, cancel-in-progress, group, env, CARGO_PROFILE_TEST_DEBUG, CARGO_TERM_COLOR, name, permissions (+1 more)

### Community 147 - "steps"
Cohesion: 0.40
Nodes (10): steps, steps, steps, steps, id, if, name, run (+2 more)

### Community 148 - "publish-wasm.yml"
Cohesion: 0.20
Nodes (9): env, CARGO_TERM_COLOR, jobs, name, on, push, workflow_dispatch, branches (+1 more)

### Community 149 - "test_probe_backend_evidence.py"
Cohesion: 0.53
Nodes (5): alternate_payload(), EvidenceComparisonTests, item(), local_payload(), page()

### Community 150 - "score_text"
Cohesion: 0.29
Nodes (8): choose_best_cmap_decode(), score_text(), score_text_cjk(), score_text_cjk_vs_ascii_garbage(), score_text_english_still_works(), text_score(), TextScore, .WORD_POINTS

### Community 151 - "paint_pdf"
Cohesion: 0.24
Nodes (3): paint_pdf(), TestDocumentInformation, TestTextPaint

### Community 152 - "pdf-inspector"
Cohesion: 0.22
Nodes (8): Architecture, Binaries, Build & Test, Conventions, Debugging, Key design decisions, pdf-inspector, Testing

### Community 153 - "pdf-inspector"
Cohesion: 0.22
Nodes (8): Architecture, Binaries, Build & Test, Conventions, Debugging, Key design decisions, pdf-inspector, Testing

### Community 154 - "with"
Cohesion: 0.22
Nodes (9): with, bun-version, components, key, python-version, shared-key, targets, toolchain (+1 more)

### Community 155 - "build"
Cohesion: 0.25
Nodes (9): if, name, needs, runs-on, strategy, build, strategy, fail-fast (+1 more)

### Community 156 - "check-version"
Cohesion: 0.22
Nodes (9): if, name, outputs, runs-on, check-version, changed, package_exists, published (+1 more)

### Community 157 - "PdfType"
Cohesion: 0.28
Nodes (9): classify_pdf(), classify_pdf_impl(), convert_pdf_type(), PdfClassification, PdfType, ImageBased, Mixed, Scanned (+1 more)

### Community 158 - "compose_detached_spacing_accents"
Cohesion: 0.28
Nodes (9): accent_overlap(), combining_mark_of_spacing_accent(), compose_detached_spacing_accents(), composing_an_accent_drops_its_clip_entry_with_it(), end_glyph(), lone_spacing_accent(), RunEnd, First (+1 more)

### Community 159 - "FontClass"
Cohesion: 0.22
Nodes (9): FontClass, Blackboard, Bold, Extension, Fraktur, Italic, Roman, Script (+1 more)

### Community 160 - "pdf-inspector"
Cohesion: 0.25
Nodes (8): Benchmark, Coordinate frame, Features, Functions, Install, pdf-inspector, Processing modes, Types

### Community 161 - "build"
Cohesion: 0.25
Nodes (8): name, runs-on, strategy, os, runner, build, include, matrix

### Community 162 - "jobs"
Cohesion: 0.25
Nodes (8): name, runs-on, jobs, fmt, ocr-runtime, name, runs-on, timeout-minutes

### Community 163 - "steps"
Cohesion: 0.39
Nodes (8): steps, steps, steps, steps, id, name, run, uses

### Community 164 - "check-version"
Cohesion: 0.25
Nodes (8): if, name, outputs, runs-on, check-version, changed, published, version

### Community 165 - "probe-indent.mjs"
Cohesion: 0.25
Nodes (4): crops, dpi, pdf, require

### Community 166 - "PdfResult"
Cohesion: 0.39
Nodes (7): detect_pdf(), FontCmapGaps, PdfResult, process_pdf(), process_pdf_impl(), to_napi_font_cmap_gaps(), to_napi_result()

### Community 167 - "extract_text_in_regions_bytes"
Cohesion: 0.32
Nodes (6): convert_region_results(), extract_text_in_regions(), extract_text_in_regions_bytes(), parse_page_regions(), PyPageRegionTexts, PyRegionText

### Community 168 - "and Report to Employer"
Cohesion: 0.25
Nodes (7): and Report to Employer, Employee’s Daily Record of Tips, Instructions, Instructions (continued), of Tips to EmployerOMB No. 1545-0065, Publication 1244, This publication contains:

### Community 171 - "pdf-inspector"
Cohesion: 0.29
Nodes (7): API reference, Benchmark, Features, Install, pdf-inspector, Types, Usage

### Community 172 - "Usage"
Cohesion: 0.29
Nodes (7): Complete OCR API, OCR Markdown assembly and native fusion, Optional native page rendering, Optional OCR engine, Selective routing and lazy model acquisition, Usage, Vision extension contracts

### Community 173 - "check-version"
Cohesion: 0.29
Nodes (7): if, name, outputs, runs-on, check-version, changed, version

### Community 174 - "steps"
Cohesion: 0.48
Nodes (7): steps, steps, steps, id, name, run, uses

### Community 175 - "API"
Cohesion: 0.29
Nodes (7): API, Async variants, `classifyPdf(buffer: Buffer): PdfClassification`, `extractTextInRegions(buffer: Buffer, pageRegions: PageRegions[], options?: FrameOptions): PageRegionTexts[]`, `extractTextWithPositions(buffer: Buffer, pages?: number[], options?: FrameOptions): TextItem[]`, `extractTextWithPositionsAndRotations(buffer: Buffer, pages?: number[], options?: FrameOptions): PositionedText`, `processPdfWithOcr(buffer: Buffer, options?: OcrOptions): Promise<OcrPdfResult>`

### Community 176 - "PDF Inspector"
Cohesion: 0.29
Nodes (7): Benchmark, Features, Install, License, PDF Inspector, Platforms, Types

### Community 178 - "Object"
Cohesion: 0.33
Nodes (6): assign_cid_width(), assign_cid_width_range(), parse_cid_w_array(), parse_cid_w_array_range_and_consecutive(), parse_cid_w_array_repeated_full_ranges_stay_bounded(), resolve_number()

### Community 179 - "FontEncoding"
Cohesion: 0.33
Nodes (7): blank_glyph_reads_as_space(), differences_reading(), is_invisible_format(), NamedReading, Text, Unread, FontEncoding

### Community 180 - "MathGate"
Cohesion: 0.29
Nodes (6): MathGate, Invisible, NoGlyphs, NonMathFonts, Pass, Unmapped

### Community 181 - "try_split_financial_item"
Cohesion: 0.48
Nodes (6): expand_consolidated_items(), has_alphabetic_words(), is_dash_token(), is_numeric_token(), tokenize_financial_values(), try_split_financial_item()

### Community 183 - "@firecrawl/pdf-inspector-wasm"
Cohesion: 0.29
Nodes (6): Browser behavior, Build from source, @firecrawl/pdf-inspector-wasm, Install, License, Usage

### Community 184 - "OCR runtime setup"
Cohesion: 0.33
Nodes (5): Hosted fallback boundary, Install the shared libraries, Model cache and offline mode, OCR runtime setup, Validated versions

### Community 185 - "ocr"
Cohesion: 0.33
Nodes (6): ocr, name, runs-on, steps, strategy, fail-fast

### Community 186 - "Quick start"
Cohesion: 0.33
Nodes (6): Browser WebAssembly, CLI, Node.js, Python, Quick start, Rust

### Community 187 - "numbered_glyph_name"
Cohesion: 0.47
Nodes (6): numbered_glyph_name(), numbered_glyph_names_are_recognized(), NumberedGlyph, Cid, Index, resolve_numbered_glyph_names()

### Community 188 - "ItemType"
Cohesion: 0.33
Nodes (6): item_type_str(), ItemType, FormField, Image, Link, Text

### Community 189 - "gap_fill_class"
Cohesion: 0.47
Nodes (6): cased_script_block(), gap_fill_class(), GapFillClass, Digit, Lower, Upper

### Community 190 - "font_metadata_items"
Cohesion: 0.53
Nodes (6): face_style(), font_metadata_items(), mixed_line(), test_bold_from_weight_credits_the_weight_class_after_the_name_and_flags(), test_bold_source_names_where_the_default_verdict_came_from(), test_fixed_pitch_is_declared_or_measured()

### Community 191 - "[1.18.0] - 2026-09-07"
Cohesion: 0.40
Nodes (5): [1.18.0] - 2026-09-07, Added, Changed, Fixed, Included pull requests

### Community 193 - "FontUse"
Cohesion: 0.40
Nodes (5): FontUse, Arabic, Hebrew, Latin, PaintedGlyph

### Community 194 - "on"
Cohesion: 0.40
Nodes (5): on, pull_request, push, branches, branches

### Community 195 - "include"
Cohesion: 0.40
Nodes (5): build-flags, cflags, runner, target, include

### Community 196 - "on"
Cohesion: 0.40
Nodes (5): on, push, workflow_dispatch, branches, paths

### Community 197 - "sdist"
Cohesion: 0.40
Nodes (5): sdist, if, name, needs, runs-on

### Community 198 - "on"
Cohesion: 0.40
Nodes (5): on, push, workflow_dispatch, branches, paths

### Community 199 - "build"
Cohesion: 0.40
Nodes (5): if, name, needs, runs-on, build

### Community 200 - "permissions"
Cohesion: 0.50
Nodes (5): permissions, permissions, contents, id-token, permissions

### Community 201 - "publish"
Cohesion: 0.40
Nodes (5): publish, if, name, needs, runs-on

### Community 202 - "PdfType"
Cohesion: 0.40
Nodes (5): PdfType, ImageBased, Mixed, Scanned, TextBased

### Community 203 - "ScanStrategy"
Cohesion: 0.40
Nodes (5): ScanStrategy, EarlyExit, Full, Pages, Sample

### Community 204 - "Level"
Cohesion: 0.40
Nodes (5): classify(), Level, Main, Sub, Sup

### Community 205 - "ProgramFallback"
Cohesion: 0.40
Nodes (5): EntryBuild, ProgramFallback, Always, Never, WhenSparse

### Community 208 - "[1.19.0] - 2026-09-09"
Cohesion: 0.50
Nodes (4): [1.19.0] - 2026-09-09, Added, Changed, Fixed

### Community 209 - "[1.20.0] - 2026-09-14"
Cohesion: 0.50
Nodes (4): [1.20.0] - 2026-09-14, Added, Changed, Fixed

### Community 210 - "[1.21.0] - 2026-09-18"
Cohesion: 0.50
Nodes (4): [1.21.0] - 2026-09-18, Added, Changed, Fixed

### Community 211 - "[1.22.0] - 2026-09-20"
Cohesion: 0.50
Nodes (4): [1.22.0] - 2026-09-20, Added, Changed, Fixed

### Community 212 - "[1.24.0] - 2026-09-22"
Cohesion: 0.50
Nodes (4): [1.24.0] - 2026-09-22, Added, Changed, Fixed

### Community 213 - "Publishing"
Cohesion: 0.50
Nodes (3): Publishing, Release steps, Trusted publishers

### Community 214 - "steps"
Cohesion: 0.50
Nodes (4): name, runs-on, steps, clippy

### Community 215 - "steps"
Cohesion: 0.50
Nodes (4): test, name, runs-on, steps

### Community 216 - "smoke-test"
Cohesion: 0.50
Nodes (4): smoke-test, name, needs, runs-on

### Community 218 - "Security Policy"
Cohesion: 0.50
Nodes (3): Reporting a Vulnerability, Scope, Security Policy

### Community 219 - "shannon-entropy-p1-2.md"
Cohesion: 0.50
Nodes (3): A Mathematical Theory of Communication, By C. E. SHANNON, Tbandwidth for signal-to-noise ratio has intensified the interest in a general theory of communication. A

### Community 220 - "[1.23.0] - 2026-09-21"
Cohesion: 0.67
Nodes (3): [1.23.0] - 2026-09-21, Added, Fixed

### Community 221 - "[1.25.0] - 2026-09-25"
Cohesion: 0.67
Nodes (3): [1.25.0] - 2026-09-25, Added, Fixed

### Community 222 - "[1.26.0] - 2026-11-13"
Cohesion: 0.67
Nodes (3): [1.26.0] - 2026-11-13, Added, Fixed

### Community 223 - "CmapKind"
Cohesion: 0.67
Nodes (3): CmapKind, Symbol, Unicode

### Community 224 - "env"
Cohesion: 0.67
Nodes (3): CFLAGS_aarch64_unknown_linux_gnu, GITHUB_TOKEN, env

### Community 226 - "CoordinateFrame"
Cohesion: 0.67
Nodes (3): CoordinateFrame, UserSpace, VisiblePageBox

### Community 227 - "PositionedBlockKind"
Cohesion: 0.67
Nodes (3): PositionedBlockKind, Image, Table

## Knowledge Gaps
- **300 isolated node(s):** `pdf-inspector`, `Hebrew`, `Arabic`, `Latin`, `WordRuns` (+295 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1279 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `TextItem` connect `TextItem` to `detect_chart_regions`, `src/lib.rs`, `extractor/mod.rs`, `content_stream.rs`, `integration_tests.rs`, `fusion.rs`, `markdown/mod.rs`, `underline.rs`, `detect_rects.rs`, `layout.rs`, `position_options`, `pipeline.rs`, `types.rs`, `text_utils.rs`, `tables/mod.rs`, `extract_page_text_items_with_options`, `detect_heuristic.rs`, `detect_lines.rs`, `display_frame.rs`, `extract_text_with_positions_mem`, `xobjects.rs`, `word_gaps.rs`, `PdfError`, `extract_tables_with_structure_cells_mem`, `compose_detached_spacing_accents`, `structured.rs`, `convert.rs`, `scripts.rs`, `pdfium.rs`, `heading.rs`, `text_quality.rs`, `try_split_financial_item`, `MarkdownOptions`, `grid.rs`, `analysis.rs`, `make_item`, `ItemType`, `font_metadata_items`, `furniture.rs`, `extract_tables_in_regions_mem_with_options`, `Table`, `clip_boundaries.rs`, `pdf2md.rs`, `merge_text_items_with_clips`, `make_text_item`, `horizontal_scale.rs`, `extract_page_text_items`, `item`, `detect_struct.rs`, `snap_edges`, `detect_table_in_region`, `detect_tables_with_page_width`, `preprocess.rs`, `symbol_rewrite_evidence.rs`, `make_item_fs`?**
  _High betweenness centrality (0.163) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `TextItem` (e.g. with `convert_text_items()` and `credible_native_recovery()`) actually correct?**
  _`TextItem` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `pdf-inspector`, `Hebrew`, `Arabic` to the rest of the system?**
  _300 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `integration_tests.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.01949936513694903 - nodes in this community are weakly interconnected._
- **Why does `ItemType` connect `ItemType` to `integration_tests.rs`, `src/lib.rs`, `extractor/mod.rs`, `content_stream.rs`, `fusion.rs`, `underline.rs`, `detect_rects.rs`, `layout.rs`, `types.rs`, `text_utils.rs`, `tables/mod.rs`, `detect_heuristic.rs`, `detect_lines.rs`, `display_frame.rs`, `xobjects.rs`, `word_gaps.rs`, `structured.rs`, `TextItem`, `scripts.rs`, `python.rs`, `pdfium.rs`, `heading.rs`, `grid.rs`, `furniture.rs`, `clip_boundaries.rs`, `pdf2md.rs`, `detect_struct.rs`, `preprocess.rs`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `PdfError` (e.g. with `print_error()` and `extract_items_json()`) actually correct?**
  _`PdfError` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `src/lib.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.02763006985715775 - nodes in this community are weakly interconnected._