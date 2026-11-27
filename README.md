# مكتبة optuna للغة APL

كلمات عربية للغة APL تلف optuna, optuna.artifacts.exceptions, optuna.cli, optuna.distributions, optuna.exceptions, optuna.importance, optuna.logging, optuna.progress_bar, optuna.pruners, optuna.search_space.group_decomposed, optuna.search_space.intersection, optuna.storages, optuna.study.study, optuna.terminator.callback, optuna.terminator.erroreval, optuna.terminator.improvement.emmr, optuna.terminator.improvement.evaluator, optuna.terminator.median_erroreval, optuna.terminator.terminator.

## التثبيت

```
عمار مكتبة تحميل optuna
```

أو من داخل مشروعك:

```apl
استورد optuna
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها optuna، optuna.artifacts.exceptions، optuna.cli، optuna.distributions، optuna.exceptions، optuna.importance، optuna.logging، optuna.progress_bar، optuna.pruners، optuna.search_space.group_decomposed، optuna.search_space.intersection، optuna.storages، optuna.study.study، optuna.terminator.callback، optuna.terminator.erroreval، optuna.terminator.improvement.emmr، optuna.terminator.improvement.evaluator، optuna.terminator.median_erroreval، optuna.terminator.terminator، فلازم تكون متسطبة:

```
pip install optuna optuna.artifacts.exceptions optuna.cli optuna.distributions optuna.exceptions optuna.importance optuna.logging optuna.progress_bar optuna.pruners optuna.search_space.group_decomposed optuna.search_space.intersection optuna.storages optuna.study.study optuna.terminator.callback optuna.terminator.erroreval optuna.terminator.improvement.emmr optuna.terminator.improvement.evaluator optuna.terminator.median_erroreval optuna.terminator.terminator
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `أوبتونا_ارتيفاكتس_يكسيبتيونس_ارتيفاكت_نوت_فاوند` | `optuna.artifacts.exceptions.ArtifactNotFound` | دالة |
| `أوبتونا_تسجيل_إنشاء_افتراضي_فورماتير` | `optuna.logging.create_default_formatter` | دالة |
| `أوبتونا_تسجيل_جلب_فيربوسيتي` | `optuna.logging.get_verbosity` | دالة |
| `أوبتونا_تسجيل_جلب_لوجير` | `optuna.logging.get_logger` | دالة |
| `أوبتونا_تسجيل_ديسابل_افتراضي_هاندلير` | `optuna.logging.disable_default_handler` | دالة |
| `أوبتونا_تسجيل_ديسابل_بروباجاتيون` | `optuna.logging.disable_propagation` | دالة |
| `أوبتونا_تسجيل_ضبط_فيربوسيتي` | `optuna.logging.set_verbosity` | دالة |
| `أوبتونا_تسجيل_ينابل_افتراضي_هاندلير` | `optuna.logging.enable_default_handler` | دالة |
| `أوبتونا_تسجيل_ينابل_بروباجاتيون` | `optuna.logging.enable_propagation` | دالة |
| `أوبتونا_تيرميناتور_تيرميناتور_أساس_تيرميناتور` | `optuna.terminator.terminator.BaseTerminator` | دالة |
| `أوبتونا_تيرميناتور_تيرميناتور_أساس_تيرميناتور_شاولد_تيرمينات` | `optuna.terminator.terminator.BaseTerminator.should_terminate` | دالة |
| `أوبتونا_تيرميناتور_تيرميناتور_تيرميناتور` | `optuna.terminator.terminator.Terminator` | دالة |
| `أوبتونا_تيرميناتور_تيرميناتور_تيرميناتور_شاولد_تيرمينات` | `optuna.terminator.terminator.Terminator.should_terminate` | دالة |
| `أوبتونا_تيرميناتور_رد_نداء_تيرميناتور_رد_نداء` | `optuna.terminator.callback.TerminatorCallback` | دالة |
| `أوبتونا_تيرميناتور_وسيط_يروريفال_وسيط_خطأ_يفالواتور` | `optuna.terminator.median_erroreval.MedianErrorEvaluator` | دالة |
| `أوبتونا_تيرميناتور_وسيط_يروريفال_وسيط_خطأ_يفالواتور_يفالوات` | `optuna.terminator.median_erroreval.MedianErrorEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_أساس_خطأ_يفالواتور` | `optuna.terminator.erroreval.BaseErrorEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_أساس_خطأ_يفالواتور_يفالوات` | `optuna.terminator.erroreval.BaseErrorEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_ريبورت_كروس_فاليداتيون_سكوريس` | `optuna.terminator.erroreval.report_cross_validation_scores` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_ستاتيك_خطأ_يفالواتور` | `optuna.terminator.erroreval.StaticErrorEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_ستاتيك_خطأ_يفالواتور_يفالوات` | `optuna.terminator.erroreval.StaticErrorEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_كروس_فاليداتيون_خطأ_يفالواتور` | `optuna.terminator.erroreval.CrossValidationErrorEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يروريفال_كروس_فاليداتيون_خطأ_يفالواتور_يفالوات` | `optuna.terminator.erroreval.CrossValidationErrorEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_أساس_يمبروفيمينت_يفالواتور` | `optuna.terminator.improvement.evaluator.BaseImprovementEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_أساس_يمبروفيمينت_يفالواتور_يفالوات` | `optuna.terminator.improvement.evaluator.BaseImprovementEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_بيست_قيمة_ستاجناتيون_يفالواتور` | `optuna.terminator.improvement.evaluator.BestValueStagnationEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_بيست_قيمة_ستاجناتيون_يفالواتور_يفالوات` | `optuna.terminator.improvement.evaluator.BestValueStagnationEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_ريجريت_باوند_يفالواتور` | `optuna.terminator.improvement.evaluator.RegretBoundEvaluator` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يفالواتور_ريجريت_باوند_يفالواتور_يفالوات` | `optuna.terminator.improvement.evaluator.RegretBoundEvaluator.evaluate` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يمر_EMMR_يفالواتور` | `optuna.terminator.improvement.emmr.EMMREvaluator` | دالة |
| `أوبتونا_تيرميناتور_يمبروفيمينت_يمر_EMMR_يفالواتور_يفالوات` | `optuna.terminator.improvement.emmr.EMMREvaluator.evaluate` | دالة |
| `أوبتونا_ديستريبوتيونس_أساس_ديستريبوتيون` | `optuna.distributions.BaseDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_أساس_ديستريبوتيون_إلى_يكستيرنال_ريبر` | `optuna.distributions.BaseDistribution.to_external_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_أساس_ديستريبوتيون_إلى_ينتيرنال_ريبر` | `optuna.distributions.BaseDistribution.to_internal_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_أساس_ديستريبوتيون_سينجل` | `optuna.distributions.BaseDistribution.single` | دالة |
| `أوبتونا_ديستريبوتيونس_تشيك_ديستريبوتيون_كومباتيبيليتي` | `optuna.distributions.check_distribution_compatibility` | دالة |
| `أوبتونا_ديستريبوتيونس_جسون_إلى_ديستريبوتيون` | `optuna.distributions.json_to_distribution` | دالة |
| `أوبتونا_ديستريبوتيونس_ديستريبوتيون_إلى_جسون` | `optuna.distributions.distribution_to_json` | دالة |
| `أوبتونا_ديستريبوتيونس_ديسكريت_ونيفورم_ديستريبوتيون` | `optuna.distributions.DiscreteUniformDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_سجل_ونيفورم_ديستريبوتيون` | `optuna.distributions.LogUniformDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_ديستريبوتيون` | `optuna.distributions.IntDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_ديستريبوتيون_إلى_يكستيرنال_ريبر` | `optuna.distributions.IntDistribution.to_external_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_ديستريبوتيون_إلى_ينتيرنال_ريبر` | `optuna.distributions.IntDistribution.to_internal_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_ديستريبوتيون_سينجل` | `optuna.distributions.IntDistribution.single` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_سجل_ونيفورم_ديستريبوتيون` | `optuna.distributions.IntLogUniformDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_صحيح_ونيفورم_ديستريبوتيون` | `optuna.distributions.IntUniformDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_عشري_ديستريبوتيون` | `optuna.distributions.FloatDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_عشري_ديستريبوتيون_إلى_ينتيرنال_ريبر` | `optuna.distributions.FloatDistribution.to_internal_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_عشري_ديستريبوتيون_سينجل` | `optuna.distributions.FloatDistribution.single` | دالة |
| `أوبتونا_ديستريبوتيونس_كاتيجوريكال_ديستريبوتيون` | `optuna.distributions.CategoricalDistribution` | دالة |
| `أوبتونا_ديستريبوتيونس_كاتيجوريكال_ديستريبوتيون_إلى_يكستيرنال_ريبر` | `optuna.distributions.CategoricalDistribution.to_external_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_كاتيجوريكال_ديستريبوتيون_إلى_ينتيرنال_ريبر` | `optuna.distributions.CategoricalDistribution.to_internal_repr` | دالة |
| `أوبتونا_ديستريبوتيونس_كاتيجوريكال_ديستريبوتيون_سينجل` | `optuna.distributions.CategoricalDistribution.single` | دالة |
| `أوبتونا_ديستريبوتيونس_ونيفورم_ديستريبوتيون` | `optuna.distributions.UniformDistribution` | دالة |
| `أوبتونا_ستودي_ستودي_إنشاء_ستودي` | `optuna.study.study.create_study` | دالة |
| `أوبتونا_ستودي_ستودي_احذف_ستودي` | `optuna.study.study.delete_study` | دالة |
| `أوبتونا_ستودي_ستودي_انسخ_ستودي` | `optuna.study.study.copy_study` | دالة |
| `أوبتونا_ستودي_ستودي_جلب_كل_ستودي_سوماريس` | `optuna.study.study.get_all_study_summaries` | دالة |
| `أوبتونا_ستودي_ستودي_جلب_كل_ستودي_ناميس` | `optuna.study.study.get_all_study_names` | دالة |
| `أوبتونا_ستودي_ستودي_حمّل_ستودي` | `optuna.study.study.load_study` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي` | `optuna.study.study.Study` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_أضف_تريال` | `optuna.study.study.Study.add_trial` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_أضف_تريالس` | `optuna.study.study.Study.add_trials` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_إيقاف` | `optuna.study.study.Study.stop` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_اسك` | `optuna.study.study.Study.ask` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_تريالس_داتافرام` | `optuna.study.study.Study.trials_dataframe` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_تيل` | `optuna.study.study.Study.tell` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_جلب_تريالس` | `optuna.study.study.Study.get_trials` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_ضبط_متري_ناميس` | `optuna.study.study.Study.set_metric_names` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_ضبط_وسير_اتر` | `optuna.study.study.Study.set_user_attr` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_وبتيميز` | `optuna.study.study.Study.optimize` | دالة |
| `أوبتونا_ستودي_ستودي_ستودي_ينكويوي_تريال` | `optuna.study.study.Study.enqueue_trial` | دالة |
| `أوبتونا_ستوراجيس_جلب_ستوراج` | `optuna.storages.get_storage` | دالة |
| `أوبتونا_سيرتش_سباك_تقاطع_تقاطع_سيرتش_سباك` | `optuna.search_space.intersection.IntersectionSearchSpace` | دالة |
| `أوبتونا_سيرتش_سباك_تقاطع_تقاطع_سيرتش_سباك_2` | `optuna.search_space.intersection.intersection_search_space` | دالة |
| `أوبتونا_سيرتش_سباك_تقاطع_تقاطع_سيرتش_سباك_كالكولات` | `optuna.search_space.intersection.IntersectionSearchSpace.calculate` | دالة |
| `أوبتونا_كلي_سيل_قيمة` | `optuna.cli.CellValue` | دالة |
| `أوبتونا_كلي_سيل_قيمة_جلب_نص` | `optuna.cli.CellValue.get_string` | دالة |
| `أوبتونا_كلي_سيل_قيمة_ويدث` | `optuna.cli.CellValue.width` | دالة |
| `أوبتونا_كلي_قيمة_نوع` | `optuna.cli.ValueType` | دالة |
| `أوبتونا_كلي_مين` | `optuna.cli.main` | دالة |
| `أوبتونا_يكسيبتيونس_CLI_وساج_خطأ` | `optuna.exceptions.CLIUsageError` | دالة |
| `أوبتونا_يكسيبتيونس_تريال_برونيد` | `optuna.exceptions.TrialPruned` | دالة |
| `أوبتونا_يكسيبتيونس_حدّث_فينيشيد_تريال_خطأ` | `optuna.exceptions.UpdateFinishedTrialError` | دالة |
| `أوبتونا_يكسيبتيونس_دوبليكاتيد_ستودي_خطأ` | `optuna.exceptions.DuplicatedStudyError` | دالة |
| `أوبتونا_يكسيبتيونس_ستوراج_ينتيرنال_خطأ` | `optuna.exceptions.StorageInternalError` | دالة |
| `أوبتونا_يكسيبتيونس_وبتونا_خطأ` | `optuna.exceptions.OptunaError` | دالة |
| `أوبتونا_يكسيبتيونس_يكسبيريمينتال_وارنينج` | `optuna.exceptions.ExperimentalWarning` | دالة |
| `أوبتونا_يمبورتانك_جلب_بارام_يمبورتانسيس` | `optuna.importance.get_param_importances` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `optuna_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي optuna، optuna.artifacts.exceptions، optuna.cli، optuna.distributions، optuna.exceptions، optuna.importance، optuna.logging، optuna.progress_bar، optuna.pruners، optuna.search_space.group_decomposed، optuna.search_space.intersection، optuna.storages، optuna.study.study، optuna.terminator.callback، optuna.terminator.erroreval، optuna.terminator.improvement.emmr، optuna.terminator.improvement.evaluator، optuna.terminator.median_erroreval، optuna.terminator.terminator، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
