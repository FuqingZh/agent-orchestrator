# Upstream migration map

Status: current for direct upstream `v0.12.10` synchronization
(`ed88a86d12027e0e37aa793d2f016165dde18e83`)

The runtime source follows upstream `v0.12.10`. The migration files below are
the only fork-line compatibility retained in the candidate. Already-published
fork migrations are immutable; upstream migrations that collide with an
unpublished fork number are copied byte-for-byte to the next available number.

## Fork-line immutable history

These files are retained because fork databases may have recorded their
versions. They do not restore the fork runtime behavior that created them.

| Version | File | Role |
| ---: | --- | --- |
| 37 | `0037_workflow_issue_runs.sql` | shipped fork history; later dropped |
| 38 | `0038_drop_worker_idle_outbox.sql` | upstream 0037 content, mapped |
| 39 | `0039_drop_workflow_issue_runs.sql` | shipped fork history; later dropped |
| 40 | `0040_orchestrator_reengagement.sql` | upstream 0038 content, mapped |
| 41 | `0041_repair_orchestrator_reengagement.sql` | repair for deployed fork version-40 collision |
| 42 | `0042_drop_orchestrator_reengagement.sql` | upstream 0039 content, mapped |
| 43 | `0043_add_session_diff_base.sql` | upstream 0040 content, mapped |
| 44 | `0044_notification_resolution.sql` | upstream 0041 content, mapped |
| 45 | `0045_review_run_unique_per_harness.sql` | upstream 0042 content, mapped |
| 46 | `0046_add_session_pinned.sql` | upstream 0043 content, mapped |
| 47 | `0047_backfill_review_run_batch_id.sql` | upstream 0044 content, mapped |
| 48 | `0048_agent_model_catalog.sql` | upstream 0047 content, mapped |
| 49 | `0049_reconcile_v0121_native_lineage.sql` | append-only native-lineage reconciliation |

## Upstream source and candidate mapping

The SHA-256 column is over the complete SQL file. Mapped rows must remain
byte-identical to the source file at the recorded upstream commit.

| Upstream source | Upstream commit | Candidate path | SHA-256 |
| --- | --- | --- | --- |
| `0037_drop_worker_idle_outbox.sql` | `2f6d98f272afa2cd9ea142511fe3a9197d94d2c6` | `0038_drop_worker_idle_outbox.sql` | `abf41789032c9a9bc25e21364d07d3c19dc3ad5e76a6e327e195a87f32947342` |
| `0038_orchestrator_reengagement.sql` | `79a70e82fa455824568e25b9530a8e2241314cec` | `0040_orchestrator_reengagement.sql` | `f2b14364b6abad489e941dac5c9e40e2678c8f5054ddfcd734ff7d09ad6db3ca` |
| `0039_drop_orchestrator_reengagement.sql` | `ef4d6c124226c715bef3d02777b89bf201dd4b96` | `0042_drop_orchestrator_reengagement.sql` | `01b2baa49b6fcc0c461f05e8b8bcf07a7f971ff8fcaee80425b53d0c8b752cf4` |
| `0040_add_session_diff_base.sql` | `e8cc5f3e2689a698a38504a99fe773a04af240e5` | `0043_add_session_diff_base.sql` | `1b1001d774bcb30aec24de8803bac0090b12c1fa3252d8f9b45ed74e0f9596f9` |
| `0041_notification_resolution.sql` | `1bd62cdfdd14cdd286e985be1528fa264d1659e2` | `0044_notification_resolution.sql` | `4aed8877163cd39674716564262376449a3a61a5959468e6c33d2b308c34e112` |
| `0042_review_run_unique_per_harness.sql` | `66240ab24ea78d1e6e2b1baa34c6796a1a7494dc` | `0045_review_run_unique_per_harness.sql` | `679218370fde19c9f534395037055f74acd84877b119bc4d9d9c46471a405074` |
| `0043_add_session_pinned.sql` | `bfb69fbe7f362d7a142576eb374b756c7d177992` | `0046_add_session_pinned.sql` | `bfb32829e648bf051051d88b85fd8c459b95cd87b485d2b7f211043936427a68` |
| `0044_backfill_review_run_batch_id.sql` | `ad153c1f5630dd7c0191e14a9d72c0c31fa0dd9e` | `0047_backfill_review_run_batch_id.sql` | `e8263c0522e9c1946fc550cc0cc4223abf87268882ee512d06b18c9c80361598` |
| `0047_agent_model_catalog.sql` | `4babacf95e8ac54595f2a21849762f82263452c1` | `0048_agent_model_catalog.sql` | `cafb59d968d0941e04219dfabefc7e8440cbfb51ef4695be9904361e2bb9c4da` |
| `0048_review_agent_session_id.sql` | `d15fd8277c1b63a1a7ebdb55735b9ed6091cf118` | `0050_review_agent_session_id.sql` | `440eac3ebdd773e4fa70824d5137ac3b1704d706618d7d947da88407c6d23a7e` |
| `0049_review_per_harness.sql` | `d15fd8277c1b63a1a7ebdb55735b9ed6091cf118` | `0051_review_per_harness.sql` | `720fb0658b813368d3ae9aab914634c85638582207f6f506fa9139a21527ff1a` |
| `0052_model_usage.sql` | `ae0541324accf9f91f8f7de48ebafa2b5692ce36` | `0052_model_usage.sql` | `949759bf63f657c3caf137e4c771d0ae8b9f0390a050278e3a22e7421726cacd` |
| `0053_allow_muse_harness.sql` | `ef8cdb30938b13c49e0837e87a3a44a4af9bc116` | `0053_allow_muse_harness.sql` | `c2b51ab364ad16adb55fc8a3ec96bc64799b525413ab22b7699c7b6dfd1cad78` |
| `0054_allow_kimchi_harness.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0054_allow_kimchi_harness.sql` | `34a8717ee151c4303a533667718715e24641ea317be83617f3b462edc17737c2` |
| `0066_chat_session_mode.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0066_chat_session_mode.sql` | `ead224c711003cd908e541877da7471ae9543d677c27f384a3e653fefc337f4c` |
| `0067_app_settings.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0067_app_settings.sql` | `9ea7872219ca96f87c912238b486ae4e9436d6f0512460085a7b4130f614e128` |
| `0068_conversation_turn_settings.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0068_conversation_turn_settings.sql` | `682d992e547853c18ba339840ee30c0c388b1d13ad2bafa90676be6c64ba1b75` |
| `0069_conversation_compaction.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0069_conversation_compaction.sql` | `033e8e43c907d00095e99697d38bdaf0fe89df93964cc96338aec551a2eaa724` |
| `0070_command_output_and_diffs.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0070_command_output_and_diffs.sql` | `4a5adf4785c577b4797a59eeeb0c079da39036d383321046d51c7d2677fc4023` |
| `0071_conversation_usage.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0071_conversation_usage.sql` | `fd9b70757705d1a1d08526ac55405f50307e3967f7fbacf0b8c57e8ba77dd388` |
| `0072_conversation_history_ops.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0072_conversation_history_ops.sql` | `5d50117620407028b172426528689ce4bd4e417a9739b8d60f9293a77621734a` |
| `0073_conversation_provider_state.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0073_conversation_provider_state.sql` | `6c89428ef2da5254d0153c7cb61409e737a1fdafe4509708426a2611552bd5a1` |
| `0074_activity_kinds_mcp_and_auto_review.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0074_activity_kinds_mcp_and_auto_review.sql` | `1271188877dc4c4bfb2545fb69d59d2b98042b90d5b408c08d207a17e571559d` |
| `0075_conversation_user_input.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0075_conversation_user_input.sql` | `f01ae95ce6a6e972fe908ed13220f5540c8533f7ef17b2778aa8ba57236bb08d` |
| `0076_conversation_delivery_content_and_cost.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0076_conversation_delivery_content_and_cost.sql` | `cf9ad10d23b4e2bf2ae6f851a4e6c65cd040f6cd9a5f84ce977bbc67d312e5f6` |
| `0077_cancelled_conversation_activities.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0077_cancelled_conversation_activities.sql` | `8a694770a46859808ccf5e806fd351157723d02ee4c213562dded8797cc5be16` |
| `0078_session_interface_transitions.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0078_session_interface_transitions.sql` | `b85f520fbd8e3ba5fee20e641e24f6ba2166ff65950c1a8b88838050eb681113` |
| `0079_session_interface_transition_delivery.sql` | `7239bb95383c55be391c19ff749b71153eb554c1` | `0079_session_interface_transition_delivery.sql` | `6fa09d17110e5c897d1fc8f9e4eed932737e25de78ccb57e68979e87fd239cca` |
| `0080_review_per_harness.sql` | `d15fd8277c1b63a1a7ebdb55735b9ed6091cf118` | `0080_review_per_harness.sql` | `56b280912add643b94a34e1a323f458e06ca900b93bc9076e3a37cf515ef3387` |
| `0081_browser_capability_verifier.sql` | `c9e1c676baee8ab2e860a8110f2539a460e73a11` | `0081_browser_capability_verifier.sql` | `aef4c4efb367a2b15a4e2d78a6c9d03543c73359573e7308e0e6d8758880676a` |
| `0082_allow_prime_agent_harness.sql` | `6c72814f9849e95ad85fe42e88fee1c540d590ad` | `0082_allow_prime_agent_harness.sql` | `36dc2d339db5f10106188a94afd33dea7a5560fd25d6047c8cea586864a90e25` |
| `0083_reconcile_kimchi_prime_agent_harnesses.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0083_reconcile_kimchi_prime_agent_harnesses.sql` | `adf02802f66c15d286574f4c854b7cd2a2e9e5494a1f8a15602840659ebe88ce` |
| `0084_add_session_auto_inject_review.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0084_add_session_auto_inject_review.sql` | `30203959a0a623e62424e7446a8f8c8f9aac1174059c83634a778a4ca15de84c` |
| `0085_agent_switching.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0085_agent_switching.sql` | `b3871aaf81c982886f3385f276aed543abdce029a62057f1a6708a3b5c643bc3` |
| `0086_workspace_repo_default_branch.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0086_workspace_repo_default_branch.sql` | `97b86b2e4f1d6e25e6c3d80e527ab7d84dadb4674419aebae0b2827b0e7aa1cc` |
| `0087_conversation_branches.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0087_conversation_branches.sql` | `c7e7e1e41bcc83361db7fb68df5b646a5aa976f5230ec9f354a7c35e92dfb98e` |
| `0088_add_auto_inject_ci_toggle.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0088_add_auto_inject_ci_toggle.sql` | `9dff9f00dd75d99af4d01b8132320eeec27def6ed8aeb3648779582e308f76f2` |
| `0089_conversation_turn_promotion.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0089_conversation_turn_promotion.sql` | `33741c89bdbd0784af5bc57cb77ca78e6f1623f0ded3bbc4494cf2e37543249f` |
| `0090_workspace_git_status.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0090_workspace_git_status.sql` | `80761bbb8e040f8980b3ae20c055a8eb51cbe5844ebc4a1412191a8b5af05512` |
| `0091_session_auto_review.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0091_session_auto_review.sql` | `23eadc0fb15cfb6f6ffd04ed77200ee96f6d77b8753aac7f753c8a95de6f7a9f` |
| `0092_pr_reviews_target_sha.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0092_pr_reviews_target_sha.sql` | `086bb2ad7f841abafbdcd262e110f990733866563c6116a8ef522f8377d321df` |
| `0093_review_run_trigger_source.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0093_review_run_trigger_source.sql` | `029186e5fad366d96c9445edf46ceb2f51b7c9bda8e35857f6933eb9afa35831` |
| `0094_agent_switch_recovery.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0094_agent_switch_recovery.sql` | `faf67199bea4edb68e5a7ae8eea82e21427da648e540cd8ff01a2ce5350ee9b5` |
| `0095_allow_omp_harness.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0095_allow_omp_harness.sql` | `eeb6474d61d52a3ff6ac39240df04699d5427ecfd7ac1567c25f339963e0023b` |
| `0096_session_worktree_base_ref.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0096_session_worktree_base_ref.sql` | `ce453048690ce8caabdaf7951c2233c05c5f6c7c44ae188f987537fb245ed22a` |
| `0097_pr_provider_identity.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0097_pr_provider_identity.sql` | `e65945c7f5fd633baff86b766ac7cc9559f8734a53d0dba45fa9274e100f1910` |
| `0098_session_native_identity_generation.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0098_session_native_identity_generation.sql` | `6c348c90ea5df7d99027f5c0f5ff0f1f2e58d79c6ea18d4f80e540a2f31d7f23` |
| `0099_interface_transition_notice_acknowledgement.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0099_interface_transition_notice_acknowledgement.sql` | `d68d08e399b9303133a0e3ba03cbb408e87fff860e9ed85a10715416ac2d3140` |
| `0100_session_model.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0100_session_model.sql` | `c77dbe643a65d7574c3cc2d6738bd9741f3e190f1feae5f80f748a5e86b43a71` |
| `0101_conversation_provider_ownership_epochs.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0101_conversation_provider_ownership_epochs.sql` | `b1211816450d9f8c5e1d588e17843275f655c13bc66e67a02197bb7467841d93` |
| `0102_canonical_usage.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0102_canonical_usage.sql` | `5cdc241881645cf1070e531c8b764af3e209e7ebe55c10f26932c52873fd58df` |
| `0103_review_run_cdc.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0103_review_run_cdc.sql` | `aa48b5dd869918c99552952f1f73c6254d9a6d1e2b4f7fba067492dc4b2c0718` |
| `0104_agent_inventory_cache.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0104_agent_inventory_cache.sql` | `ffb4ec3f32100dd48643ab144e0ce3ce8f66bed15dd515b66552bfef8d681aa5` |
| `0105_default_session_mode_chat.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0105_default_session_mode_chat.sql` | `5fcdcf60e0619c4a2db4f4789c7b0e5b795206a623825e1c2a27bf5e62791ab6` |
| `0106_pr_comment_review_id.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0106_pr_comment_review_id.sql` | `c3c58c0caf9e26dbaaa86e5b4bfafb34035c69279aa7cbec2d24b6139b594246` |
| `0107_recovered_conversation_turns.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0107_recovered_conversation_turns.sql` | `73a780f1311da4d8b711d2402c13b48ee02496eb166cda77b9016eb04cd5eb50` |
| `0108_conversation_retry_source.sql` | `c4abb3d0e19d048b48afaaf32694747212dc9e40` | `0108_conversation_retry_source.sql` | `085d76517fca1cb742db6e5b702c1c0a10d82946b89376cc4d729dd6fec631cb` |
| `0109_session_latest_user_prompt_at.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0109_session_latest_user_prompt_at.sql` | `a88f645744920aebd2b1afc40ee65ea90295ef2f6a6103f7e05e5d07eb51c0be` |
| `0110_approximate_conversation_branches.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0110_approximate_conversation_branches.sql` | `c80ed2b986f078661070c5ef2df687565e7bb1e4c4c7a65c8aed37534085c866` |
| `0111_pr_auto_inject_ci_cdc.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0111_pr_auto_inject_ci_cdc.sql` | `6cb013fc9a5b9d463332f1257a68d2163764e9dab1b75ca30cb4c286c5bee80a` |
| `0112_app_settings_cloud_offering.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0112_app_settings_cloud_offering.sql` | `b3e103ac4f86583f59b7296dba1880c0c6de3ec016aafbc1ffdf13c1f9ed7819` |
| `0113_usage_cost_estimation.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0113_usage_cost_estimation.sql` | `a8eb3809e3cebe9dcb720722444b36425ec363ad2975acb4a33501b5cce65629` |
| `0114_usage_cost_candidate_canonical_index.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0114_usage_cost_candidate_canonical_index.sql` | `41d7882c98f9074f11cef695b3f7ee8f97a876caec205961716072063b959c05` |
| `0115_usage_measurement_and_provider_usage.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0115_usage_measurement_and_provider_usage.sql` | `199e173a67bb4123c8278111853446725bef2143f040b89fff431be14e8b5f68` |
| `0116_usage_billing_provider_source.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0116_usage_billing_provider_source.sql` | `f1675c0ec92745e9935af4aa1a825772f9f855e89b9a1ee5310d8ba1acb9c5e9` |
| `0117_allow_kimi_usage.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0117_allow_kimi_usage.sql` | `e932be509b7bb72a06df9c693f09626eb1a9d7ac244522dc27c7f6c63211862c` |
| `0118_cancelled_conversation_turns.sql` | `ed88a86d12027e0e37aa793d2f016165dde18e83` | `0118_cancelled_conversation_turns.sql` | `0293cfa419bbc800074f2b550f1d3f657e3b5c498a76c805be360c4d0cf49108` |

The candidate has exactly one migration filename per numeric version. The
observed upstream `main` migrations after `v0.12.10` are outside this stable
baseline and are not reserved or cherry-picked here.
