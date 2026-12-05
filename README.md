# مكتبة stackone_defender للغة APL

مكتبة stackone_defender للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `stackone_defender`.

## التثبيت

```
عمار مكتبة تحميل stackone_defender
```

أو من داخل مشروعك:

```apl
استورد stackone_defender
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `stackone_defender`، فلازم تكون متسطبة:

```
pip install stackone-defender
```

## الكلمات اللي بتضيفها

**215 عنصراً عربياً** (الدوال: 185، الثوابت: 30).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ستاكون_ديفيندير_أنواع_باتيرن_ديفينيتيون` | `stackone_defender.types.PatternDefinition` | دالة |
| `ستاكون_ديفيندير_أنواع_باتيرن_طابق` | `stackone_defender.types.PatternMatch` | دالة |
| `ستاكون_ديفيندير_أنواع_برومبت_ديفينس_إعداد` | `stackone_defender.types.PromptDefenseConfig` | دالة |
| `ستاكون_ديفيندير_أنواع_بيانات_باونداري` | `stackone_defender.types.DataBoundary` | دالة |
| `ستاكون_ديفيندير_أنواع_ترافيرسال_إعداد` | `stackone_defender.types.TraversalConfig` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_1_نتيجة` | `stackone_defender.types.Tier1Result` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_2_إحصاءات` | `stackone_defender.types.Tier2Stats` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_2_إعداد` | `stackone_defender.types.Tier2Config` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_2_نتيجة` | `stackone_defender.types.Tier2Result` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_بروفيدير` | `stackone_defender.types.Tier3Provider` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_بروفيدير_كلاسيفي` | `stackone_defender.types.Tier3Provider.classify` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_توكين_وساج` | `stackone_defender.types.Tier3TokenUsage` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_ديسيسيون_تير_1` | `stackone_defender.types.Tier3DecisionTier1` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_ديسيسيون_تير_2` | `stackone_defender.types.Tier3DecisionTier2` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_ديسيسيون_ران` | `stackone_defender.types.Tier3DecisionRan` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_ديسيسيون_نوت_ران` | `stackone_defender.types.Tier3DecisionNotRan` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_ديسيسيون_ينبوت` | `stackone_defender.types.Tier3DecisionInput` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_سكيب` | `stackone_defender.types.Tier3Skip` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_فيرديكت` | `stackone_defender.types.Tier3Verdict` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_مقطع_ريف` | `stackone_defender.types.Tier3ChunkRef` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_مقطع_سوماري` | `stackone_defender.types.Tier3ChunkSummary` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_يسكالاتيون_باند` | `stackone_defender.types.Tier3EscalationBand` | دالة |
| `ستاكون_ديفيندير_أنواع_تير_3_يفينت` | `stackone_defender.types.Tier3Event` | دالة |
| `ستاكون_ديفيندير_أنواع_حجم_ميتريكس` | `stackone_defender.types.SizeMetrics` | دالة |
| `ستاكون_ديفيندير_أنواع_ديفينس_نتيجة` | `stackone_defender.types.DefenseResult` | دالة |
| `ستاكون_ديفيندير_أنواع_ريسكي_فيلد_إعداد` | `stackone_defender.types.RiskyFieldConfig` | دالة |
| `ستاكون_ديفيندير_أنواع_سانيتيزاتيون_كونتيكست` | `stackone_defender.types.SanitizationContext` | دالة |
| `ستاكون_ديفيندير_أنواع_سانيتيزاتيون_ميتاداتا` | `stackone_defender.types.SanitizationMetadata` | دالة |
| `ستاكون_ديفيندير_أنواع_سانيتيزاتيون_نتيجة` | `stackone_defender.types.SanitizationResult` | دالة |
| `ستاكون_ديفيندير_أنواع_ستروكتورال_علم` | `stackone_defender.types.StructuralFlag` | دالة |
| `ستاكون_ديفيندير_أنواع_فاس_تيمينجس` | `stackone_defender.types.PhaseTimings` | دالة |
| `ستاكون_ديفيندير_أنواع_فيلد_سانيتيزاتيون_نتيجة` | `stackone_defender.types.FieldSanitizationResult` | دالة |
| `ستاكون_ديفيندير_أنواع_كومولاتيف_ريسك_تراكير` | `stackone_defender.types.CumulativeRiskTracker` | دالة |
| `ستاكون_ديفيندير_أنواع_مولتيهيد_إعداد` | `stackone_defender.types.MultiheadConfig` | دالة |
| `ستاكون_ديفيندير_إعداد_إنشاء_إعداد` | `stackone_defender.config.create_config` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_رول_ستريبير_جد_رول_ماركيرس` | `stackone_defender.sanitizers.role_stripper.find_role_markers` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_رول_ستريبير_ستريب_رول_ماركيرس` | `stackone_defender.sanitizers.role_stripper.strip_role_markers` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_رول_ستريبير_يحتوي_رول_ماركيرس` | `stackone_defender.sanitizers.role_stripper.contains_role_markers` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ليت_نورماليزير_نورماليز_ليت_سبيك` | `stackone_defender.sanitizers.leet_normalizer.normalize_leet_speak` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_اربط_سطر_قسّم_كلمات` | `stackone_defender.sanitizers.normalizer.join_line_split_words` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_اطوِ_سباسيد_ليتيرس` | `stackone_defender.sanitizers.normalizer.collapse_spaced_letters` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_اناليز_سوسبيسياوس_ونيكود` | `stackone_defender.sanitizers.normalizer.analyze_suspicious_unicode` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_ستريب_كومبينينج_ماركس` | `stackone_defender.sanitizers.normalizer.strip_combining_marks` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_سوسبيسياوس_ونيكود_اناليسيس` | `stackone_defender.sanitizers.normalizer.SuspiciousUnicodeAnalysis` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_فولد_كونفوسابليس` | `stackone_defender.sanitizers.normalizer.fold_confusables` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_قسّم_جوينيد_كلمة_أزواج` | `stackone_defender.sanitizers.normalizer.split_joined_word_pairs` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_نورماليز_فور_ديتيكتيون` | `stackone_defender.sanitizers.normalizer.normalize_for_detection` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_نورماليز_كلمة_سيباراتورس` | `stackone_defender.sanitizers.normalizer.normalize_word_separators` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_نورماليز_ونيكود` | `stackone_defender.sanitizers.normalizer.normalize_unicode` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_نورماليز_وهيتيسباك` | `stackone_defender.sanitizers.normalizer.normalize_whitespace` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_نورماليزير_يحتوي_سوسبيسياوس_ونيكود` | `stackone_defender.sanitizers.normalizer.contains_suspicious_unicode` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ديتيكت_ينكودينج` | `stackone_defender.sanitizers.encoding_detector.detect_encoding` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ديكود_كل_ليفيلس` | `stackone_defender.sanitizers.encoding_detector.decode_all_levels` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ديكود_كل_ينكودينج` | `stackone_defender.sanitizers.encoding_detector.decode_all_encoding` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ريداكت_كل_ينكودينج` | `stackone_defender.sanitizers.encoding_detector.redact_all_encoding` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_يحتوي_سوسبيسياوس_ينكودينج` | `stackone_defender.sanitizers.encoding_detector.contains_suspicious_encoding` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_يحتوي_سوسبيسياوس_ينكودينج_ديب` | `stackone_defender.sanitizers.encoding_detector.contains_suspicious_encoding_deep` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_يحتوي_ينكوديد_كونتينت` | `stackone_defender.sanitizers.encoding_detector.contains_encoded_content` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ينكودينج_ديتيكتيون` | `stackone_defender.sanitizers.encoding_detector.EncodingDetection` | دالة |
| `ستاكون_ديفيندير_سانيتيزيرس_ينكودينج_ديتيكتور_ينكودينج_ديتيكتيون_نتيجة` | `stackone_defender.sanitizers.encoding_detector.EncodingDetectionResult` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_أسقط_ديسيسيون` | `stackone_defender.sfe.preprocess.DropDecision` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_جلب_افتراضي_بريديكتور` | `stackone_defender.sfe.preprocess.get_default_predictor` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_جلب_افتراضي_سف_موديل_مسار` | `stackone_defender.sfe.preprocess.get_default_sfe_model_path` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_سف_بريبروسيس` | `stackone_defender.sfe.preprocess.sfe_preprocess` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_سف_بريبروسيس_نتيجة` | `stackone_defender.sfe.preprocess.SfePreprocessResult` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_سف_بريديكتور` | `stackone_defender.sfe.preprocess.SfePredictor` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_سف_بريديكتور_بريديكت` | `stackone_defender.sfe.preprocess.SfePredictor.predict` | دالة |
| `ستاكون_ديفيندير_سف_بريبروسيس_سف_بريديكتور_بريديكت_باتش` | `stackone_defender.sfe.preprocess.SfePredictor.predict_batch` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_إنشاء_باتيرن_ديتيكتور` | `stackone_defender.classifiers.pattern_detector.create_pattern_detector` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_باتيرن_ديتيكتور` | `stackone_defender.classifiers.pattern_detector.PatternDetector` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_باتيرن_ديتيكتور_أضف_باتيرن` | `stackone_defender.classifiers.pattern_detector.PatternDetector.add_pattern` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_باتيرن_ديتيكتور_اناليز` | `stackone_defender.classifiers.pattern_detector.PatternDetector.analyze` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_باتيرن_ديتيكتور_جلب_باتيرنس` | `stackone_defender.classifiers.pattern_detector.PatternDetector.get_patterns` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرن_ديتيكتور_تير_1_اناليسيس_انسخ` | `stackone_defender.classifiers.pattern_detector.tier1_analysis_copy` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرنس_جلب_باتيرنس_حسب_سيفيريتي` | `stackone_defender.classifiers.patterns.get_patterns_by_severity` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرنس_جلب_باتيرنس_حسب_كاتيجوري` | `stackone_defender.classifiers.patterns.get_patterns_by_category` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_باتيرنس_يحتوي_صفّي_كيوردس` | `stackone_defender.classifiers.patterns.contains_filter_keywords` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_إنشاء_تير_2_كلاسيفير` | `stackone_defender.classifiers.tier2_classifier.create_tier2_classifier` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_بريبار_تشونكس` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.prepare_chunks` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_جلب_إعداد` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.get_config` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_جلب_تيمبيراتور` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.get_temperature` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_جلب_ريسك_ليفيل` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.get_risk_level` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_جلب_مولتيهيد_إعداد` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.get_multihead_config` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي_باتش` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify_batch` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي_تشونكس_باتش` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify_chunks_batch` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي_تشونكس_باتش_زوج` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify_chunks_batch_pair` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي_حسب_تشونكس` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify_by_chunks` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_كلاسيفي_حسب_سينتينك` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.classify_by_sentence` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_نورماليز` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.normalize` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_هل_ريدي` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.is_ready` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_هل_مولتيهيد` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.is_multihead` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_هل_ينجيكتيون` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.is_injection` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_تير_2_كلاسيفير_وارموب` | `stackone_defender.classifiers.tier2_classifier.Tier2Classifier.warmup` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_عدد_كلمة_بيسيس` | `stackone_defender.classifiers.tier2_classifier.count_word_pieces` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_2_كلاسيفير_نورماليز_فور_كلاسيفيكاتيون` | `stackone_defender.classifiers.tier2_classifier.normalize_for_classification` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_إنشاء_لم_تير_3_بروفيدير` | `stackone_defender.classifiers.tier3_llm_provider.create_llm_tier3_provider` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_بارس_فيرديكت_جسون` | `stackone_defender.classifiers.tier3_llm_provider.parse_verdict_json` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_برومبت_ينبوت` | `stackone_defender.classifiers.tier3_llm_provider.PromptInput` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_بويلد_تير_3_ميساجيس` | `stackone_defender.classifiers.tier3_llm_provider.build_tier3_messages` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_تير_3_برومبت_تيمبلات` | `stackone_defender.classifiers.tier3_llm_provider.Tier3PromptTemplate` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_سانيتيز_تول_اسم` | `stackone_defender.classifiers.tier3_llm_provider.sanitize_tool_name` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_فاليدات_برومبت_تيمبلات` | `stackone_defender.classifiers.tier3_llm_provider.validate_prompt_template` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_لم_تير_3_بروفيدير` | `stackone_defender.classifiers.tier3_llm_provider.LlmTier3Provider` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_لم_تير_3_بروفيدير_كلاسيفي` | `stackone_defender.classifiers.tier3_llm_provider.LlmTier3Provider.classify` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_لم_كومبليتيون_ريكويست` | `stackone_defender.classifiers.tier3_llm_provider.LlmCompletionRequest` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_نيوتراليز_ماركيرس` | `stackone_defender.classifiers.tier3_llm_provider.neutralize_markers` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_وبيني_كومباتيبل_إنشاء_وبيني_كومباتيبل_تير_3_بروفيدير` | `stackone_defender.classifiers.tier3_openai_compatible.create_openai_compatible_tier3_provider` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_ورتشيستراتور_جلب_افتراضي_تير_3_بروفيدير` | `stackone_defender.classifiers.tier3_orchestrator.get_default_tier3_provider` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_ورتشيستراتور_ضبط_افتراضي_تير_3_بروفيدير` | `stackone_defender.classifiers.tier3_orchestrator.set_default_tier3_provider` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_باتش_توكين_إحصاءات` | `stackone_defender.classifiers.onnx_classifier.BatchTokenStats` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_جلب_افتراضي_موديل_مسار` | `stackone_defender.classifiers.onnx_classifier.get_default_model_path` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_جلب_أقصى_طول` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.get_max_length` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_جلب_اوتبوت_نمط` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.get_output_mode` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_جلب_تيمبيراتور` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.get_temperature` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_حمّل_موديل` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.load_model` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_عدد_توكينس` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.count_tokens` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_كلاسيفي` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.classify` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_كلاسيفي_باتش` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.classify_batch` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_كلاسيفي_باتش_زوج` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.classify_batch_pair` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_كلاسيفي_زوج` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.classify_pair` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_هل_لوديد` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.is_loaded` | دالة |
| `ستاكون_ديفيندير_كلاسيفيرس_ونكس_كلاسيفير_ونكس_كلاسيفير_وارموب` | `stackone_defender.classifiers.onnx_classifier.OnnxClassifier.warmup` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_إنشاء_برومبت_ديفينس` | `stackone_defender.core.prompt_defense.create_prompt_defense` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس` | `stackone_defender.core.prompt_defense.PromptDefense` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_اناليز` | `stackone_defender.core.prompt_defense.PromptDefense.analyze` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_جلب_إعداد` | `stackone_defender.core.prompt_defense.PromptDefense.get_config` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_ديفيند_تول_ريسولتس` | `stackone_defender.core.prompt_defense.PromptDefense.defend_tool_results` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_ديفيند_تول_ريسولتس_اسينك` | `stackone_defender.core.prompt_defense.PromptDefense.defend_tool_results_async` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_ديفيند_تول_نتيجة` | `stackone_defender.core.prompt_defense.PromptDefense.defend_tool_result` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_ديفيند_تول_نتيجة_اسينك` | `stackone_defender.core.prompt_defense.PromptDefense.defend_tool_result_async` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_هل_تير_2_ريدي` | `stackone_defender.core.prompt_defense.PromptDefense.is_tier2_ready` | دالة |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_برومبت_ديفينس_وارموب_تير_2` | `stackone_defender.core.prompt_defense.PromptDefense.warmup_tier2` | دالة |
| `ستاكون_ديفيندير_كور_تول_نتيجة_سانيتيزير_إنشاء_تول_نتيجة_سانيتيزير` | `stackone_defender.core.tool_result_sanitizer.create_tool_result_sanitizer` | دالة |
| `ستاكون_ديفيندير_كور_تول_نتيجة_سانيتيزير_تول_نتيجة_سانيتيزير` | `stackone_defender.core.tool_result_sanitizer.ToolResultSanitizer` | دالة |
| `ستاكون_ديفيندير_كور_تول_نتيجة_سانيتيزير_تول_نتيجة_سانيتيزير_سانيتيز` | `stackone_defender.core.tool_result_sanitizer.ToolResultSanitizer.sanitize` | دالة |
| `ستاكون_ديفيندير_كور_تول_نتيجة_سانيتيزير_سانيتيز_تول_نتيجة` | `stackone_defender.core.tool_result_sanitizer.sanitize_tool_result` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_استدعاء_اوتكوم` | `stackone_defender.core.tier3_policy.CallOutcome` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي` | `stackone_defender.core.tier3_policy.Tier3Policy` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_استدعاء` | `stackone_defender.core.tier3_policy.Tier3Policy.call` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_شغّل_ديسيد` | `stackone_defender.core.tier3_policy.Tier3Policy.run_decide` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_فاليدات` | `stackone_defender.core.tier3_policy.Tier3Policy.validate` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_هل_بلوك` | `stackone_defender.core.tier3_policy.Tier3Policy.is_block` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_وارن_يف_ريسكي_وفيريد` | `stackone_defender.core.tier3_policy.Tier3Policy.warn_if_risky_override` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_وفيريد_بيرميتيد` | `stackone_defender.core.tier3_policy.Tier3Policy.override_permitted` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_تير_3_بوليسي_يميت` | `stackone_defender.core.tier3_policy.Tier3Policy.emit` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_ديكود_فور_ريفيو` | `stackone_defender.core.tier3_input.decode_for_review` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_سبريد_وردير` | `stackone_defender.core.tier3_input.spread_order` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_فورمات_ريكوردس_فور_تير_3` | `stackone_defender.core.tier3_input.format_records_for_tier3` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_كونتينت_بودجيت` | `stackone_defender.core.tier3_input.content_budget` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_مقطع_تير_3_ينبوت` | `stackone_defender.core.tier3_input.chunk_tier3_input` | دالة |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_مقطع_وفيرلاب` | `stackone_defender.core.tier3_input.chunk_overlap` | دالة |
| `ستاكون_ديفيندير_كور_سينتينك_كلينير_كلين_هيغ_ريسك_كونتينت` | `stackone_defender.core.sentence_cleaner.clean_high_risk_content` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_جينيرات_باونداري_ينستروكتيونس` | `stackone_defender.utils.boundary.generate_boundary_instructions` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_جينيرات_بيانات_باونداري` | `stackone_defender.utils.boundary.generate_data_boundary` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_جينيرات_كسمل_باونداري` | `stackone_defender.utils.boundary.generate_xml_boundary` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_ستريب_باونداري_باتيرنس` | `stackone_defender.utils.boundary.strip_boundary_patterns` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_وراب_ويث_باونداري` | `stackone_defender.utils.boundary.wrap_with_boundary` | دالة |
| `ستاكون_ديفيندير_وتيلس_باونداري_يحتوي_باونداري_باتيرنس` | `stackone_defender.utils.boundary.contains_boundary_patterns` | دالة |
| `ستاكون_ديفيندير_وتيلس_ريداكت_ديسكريب_خطأ` | `stackone_defender.utils.redact.describe_error` | دالة |
| `ستاكون_ديفيندير_وتيلس_ريداكت_ريداكت_خطأ_نص` | `stackone_defender.utils.redact.redact_error_text` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_إنشاء_حجم_ميتريكس` | `stackone_defender.utils.structure.create_size_metrics` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_جلب_ورابيد_بيانات` | `stackone_defender.utils.structure.get_wrapped_data` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_حدّث_حجم_ميتريكس` | `stackone_defender.utils.structure.update_size_metrics` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_ديتيكت_ستروكتور_نوع` | `stackone_defender.utils.structure.detect_structure_type` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_شاولد_كونتينوي_ترافيرسال` | `stackone_defender.utils.structure.should_continue_traversal` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_هل_باجيناتيد_ريسبونس` | `stackone_defender.utils.structure.is_paginated_response` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_هل_بلين_وبجيكت` | `stackone_defender.utils.structure.is_plain_object` | دالة |
| `ستاكون_ديفيندير_وتيلس_ستروكتور_يستيمات_حجم` | `stackone_defender.utils.structure.estimate_size` | دالة |
| `ستاكون_ديفيندير_وتيلس_فيلد_ديتيكتيون_جلب_تول_وفيريد_فيلدس` | `stackone_defender.utils.field_detection.get_tool_override_fields` | دالة |
| `ستاكون_ديفيندير_وتيلس_فيلد_ديتيكتيون_مطابقات_ويلدكارد` | `stackone_defender.utils.field_detection.matches_wildcard` | دالة |
| `ستاكون_ديفيندير_وتيلس_فيلد_ديتيكتيون_هل_ريسكي_فيلد` | `stackone_defender.utils.field_detection.is_risky_field` | دالة |
| `ستاكون_ديفيندير_وتيلس_لفس_اسيرت_نوت_لفس_بوينتير` | `stackone_defender.utils.lfs.assert_not_lfs_pointer` | دالة |
| `ستاكون_ديفيندير_وتيلس_لفس_هل_لفس_بوينتير` | `stackone_defender.utils.lfs.is_lfs_pointer` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_إلى_وتف_16` | `stackone_defender.utils.text.to_utf16` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_ترونكات` | `stackone_defender.utils.text.truncate` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_جس_تريم` | `stackone_defender.utils.text.js_trim` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_جس_تيبيوف` | `stackone_defender.utils.text.js_typeof` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_ساف_بدء` | `stackone_defender.utils.text.safe_start` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_ساف_نهاية` | `stackone_defender.utils.text.safe_end` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_فراس_مفتاح` | `stackone_defender.utils.text.phrase_key` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_فروم_وتف_16` | `stackone_defender.utils.text.from_utf16` | دالة |
| `ستاكون_ديفيندير_وتيلس_نص_وتف_16_طول` | `stackone_defender.utils.text.utf16_len` | دالة |
| `ستاكون_ديفيندير_TIER3_برومبت_فيرسيون` | `stackone_defender.TIER3_PROMPT_VERSION` | ثابت |
| `ستاكون_ديفيندير_إعداد_MAX_ترافيرسال_DEPTH` | `stackone_defender.config.MAX_TRAVERSAL_DEPTH` | ثابت |
| `ستاكون_ديفيندير_إعداد_افتراضي_MAX_FIELD_اناليسيس_طول` | `stackone_defender.config.DEFAULT_MAX_FIELD_ANALYSIS_LENGTH` | ثابت |
| `ستاكون_ديفيندير_سف_بريبروسيس_MAX_ترافيرسال_DEPTH` | `stackone_defender.sfe.preprocess.MAX_TRAVERSAL_DEPTH` | ثابت |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_JS_CF` | `stackone_defender.classifiers.tier3_llm_provider.JS_CF` | ثابت |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_JS_WS` | `stackone_defender.classifiers.tier3_llm_provider.JS_WS` | ثابت |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_TIER3_برومبت_فيرسيون` | `stackone_defender.classifiers.tier3_llm_provider.TIER3_PROMPT_VERSION` | ثابت |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_لم_بروفيدير_جينيريك_LLM_بروفيدير_ATTR` | `stackone_defender.classifiers.tier3_llm_provider.GENERIC_LLM_PROVIDER_ATTR` | ثابت |
| `ستاكون_ديفيندير_كلاسيفيرس_تير_3_وبيني_كومباتيبل_JS_WS` | `stackone_defender.classifiers.tier3_openai_compatible.JS_WS` | ثابت |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_MAX_ترافيرسال_DEPTH` | `stackone_defender.core.prompt_defense.MAX_TRAVERSAL_DEPTH` | ثابت |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_افتراضي_MAX_FIELD_اناليسيس_طول` | `stackone_defender.core.prompt_defense.DEFAULT_MAX_FIELD_ANALYSIS_LENGTH` | ثابت |
| `ستاكون_ديفيندير_كور_برومبت_ديفينس_افتراضي_MAX_تشونكس` | `stackone_defender.core.prompt_defense.DEFAULT_MAX_CHUNKS` | ثابت |
| `ستاكون_ديفيندير_كور_تول_نتيجة_سانيتيزير_افتراضي_MAX_FIELD_اناليسيس_طول` | `stackone_defender.core.tool_result_sanitizer.DEFAULT_MAX_FIELD_ANALYSIS_LENGTH` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_SLOT_سيلينج_عامل` | `stackone_defender.core.tier3_policy.SLOT_CEILING_FACTOR` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_جينيريك_LLM_بروفيدير_ATTR` | `stackone_defender.core.tier3_policy.GENERIC_LLM_PROVIDER_ATTR` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_بوليسي_فيلور_ستريك_WARN` | `stackone_defender.core.tier3_policy.FAILURE_STREAK_WARN` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_ARRAY_سوماري_ثريشولد` | `stackone_defender.core.tier3_input.ARRAY_SUMMARY_THRESHOLD` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_CHUNK_وفيرلاب_CHARS` | `stackone_defender.core.tier3_input.CHUNK_OVERLAP_CHARS` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_JS_WS_CHARS` | `stackone_defender.core.tier3_input.JS_WS_CHARS` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_MAX_ترافيرسال_DEPTH` | `stackone_defender.core.tier3_input.MAX_TRAVERSAL_DEPTH` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_MIN_FIELD_CHARS` | `stackone_defender.core.tier3_input.MIN_FIELD_CHARS` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_افتراضي_MAX_FIELD_اناليسيس_طول` | `stackone_defender.core.tier3_input.DEFAULT_MAX_FIELD_ANALYSIS_LENGTH` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_افتراضي_MAX_تشونكس` | `stackone_defender.core.tier3_input.DEFAULT_MAX_CHUNKS` | ثابت |
| `ستاكون_ديفيندير_كور_تير_3_ينبوت_سكالار_بودجيت_فراكتيون` | `stackone_defender.core.tier3_input.SCALAR_BUDGET_FRACTION` | ثابت |
| `ستاكون_ديفيندير_كور_سينتينك_كلينير_كونتينت_سانيتيسيد_ماركير` | `stackone_defender.core.sentence_cleaner.CONTENT_SANITISED_MARKER` | ثابت |
| `ستاكون_ديفيندير_وتيلس_ريداكت_JS_WS` | `stackone_defender.utils.redact.JS_WS` | ثابت |
| `ستاكون_ديفيندير_وتيلس_لفس_LFS_بوينتير_MAGIC` | `stackone_defender.utils.lfs.LFS_POINTER_MAGIC` | ثابت |
| `ستاكون_ديفيندير_وتيلس_نص_JS_CF` | `stackone_defender.utils.text.JS_CF` | ثابت |
| `ستاكون_ديفيندير_وتيلس_نص_JS_WS` | `stackone_defender.utils.text.JS_WS` | ثابت |
| `ستاكون_ديفيندير_وتيلس_نص_JS_WS_CHARS` | `stackone_defender.utils.text.JS_WS_CHARS` | ثابت |
