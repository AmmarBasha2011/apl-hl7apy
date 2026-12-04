# مكتبة hl7apy للغة APL

مكتبة hl7apy للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `hl7apy`.

## التثبيت

```
عمار مكتبة تحميل hl7apy
```

أو من داخل مشروعك:

```apl
استورد hl7apy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `hl7apy`، فلازم تكون متسطبة:

```
pip install hl7apy
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 223، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هل_7_ابي_أساس_داتاتيبيس_DT` | `hl7apy.base_datatypes.DT` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_DTM` | `hl7apy.base_datatypes.DTM` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_FT` | `hl7apy.base_datatypes.FT` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_GTS` | `hl7apy.base_datatypes.GTS` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_ID` | `hl7apy.base_datatypes.ID` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_IS` | `hl7apy.base_datatypes.IS` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_NM` | `hl7apy.base_datatypes.NM` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_SI` | `hl7apy.base_datatypes.SI` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_ST` | `hl7apy.base_datatypes.ST` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_TM` | `hl7apy.base_datatypes.TM` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_TM_إلى_ير_7` | `hl7apy.base_datatypes.TM.to_er7` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_TN` | `hl7apy.base_datatypes.TN` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_TX` | `hl7apy.base_datatypes.TX` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_WD` | `hl7apy.base_datatypes.WD` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_أساس_بيانات_نوع` | `hl7apy.base_datatypes.BaseDataType` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_أساس_بيانات_نوع_إلى_ير_7` | `hl7apy.base_datatypes.BaseDataType.to_er7` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_تاريخ_وقت_بيانات_نوع` | `hl7apy.base_datatypes.DateTimeDataType` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_تاريخ_وقت_بيانات_نوع_إلى_ير_7` | `hl7apy.base_datatypes.DateTimeDataType.to_er7` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_تيكستوال_بيانات_نوع` | `hl7apy.base_datatypes.TextualDataType` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_تيكستوال_بيانات_نوع_إلى_ير_7` | `hl7apy.base_datatypes.TextualDataType.to_er7` | دالة |
| `هل_7_ابي_أساس_داتاتيبيس_نوميريك_بيانات_نوع` | `hl7apy.base_datatypes.NumericDataType` | دالة |
| `هل_7_ابي_بارسير_بارس_سوبكومبونينت` | `hl7apy.parser.parse_subcomponent` | دالة |
| `هل_7_ابي_بارسير_بارس_سوبكومبونينتس` | `hl7apy.parser.parse_subcomponents` | دالة |
| `هل_7_ابي_بارسير_بارس_سيجمينت` | `hl7apy.parser.parse_segment` | دالة |
| `هل_7_ابي_بارسير_بارس_سيجمينتس` | `hl7apy.parser.parse_segments` | دالة |
| `هل_7_ابي_بارسير_بارس_فيلد` | `hl7apy.parser.parse_field` | دالة |
| `هل_7_ابي_بارسير_بارس_فيلدس` | `hl7apy.parser.parse_fields` | دالة |
| `هل_7_ابي_بارسير_بارس_كومبونينت` | `hl7apy.parser.parse_component` | دالة |
| `هل_7_ابي_بارسير_بارس_كومبونينتس` | `hl7apy.parser.parse_components` | دالة |
| `هل_7_ابي_بارسير_بارس_ميساج` | `hl7apy.parser.parse_message` | دالة |
| `هل_7_ابي_بارسير_جلب_ميساج_معلومات` | `hl7apy.parser.get_message_info` | دالة |
| `هل_7_ابي_بارسير_جلب_ميساج_نوع` | `hl7apy.parser.get_message_type` | دالة |
| `هل_7_ابي_تشيك_فاليداتيون_ليفيل` | `hl7apy.check_validation_level` | دالة |
| `هل_7_ابي_تشيك_فيرسيون` | `hl7apy.check_version` | دالة |
| `هل_7_ابي_تشيك_ينكودينج_تشارس` | `hl7apy.check_encoding_chars` | دالة |
| `هل_7_ابي_جد_ريفيرينك` | `hl7apy.find_reference` | دالة |
| `هل_7_ابي_جلب_افتراضي_فاليداتيون_ليفيل` | `hl7apy.get_default_validation_level` | دالة |
| `هل_7_ابي_جلب_افتراضي_فيرسيون` | `hl7apy.get_default_version` | دالة |
| `هل_7_ابي_جلب_افتراضي_ينكودينج_تشارس` | `hl7apy.get_default_encoding_chars` | دالة |
| `هل_7_ابي_حمّل_ريفيرينك` | `hl7apy.load_reference` | دالة |
| `هل_7_ابي_حمّل_ليبراري` | `hl7apy.load_library` | دالة |
| `هل_7_ابي_حمّل_ميساج_بروفيل` | `hl7apy.load_message_profile` | دالة |
| `هل_7_ابي_ضبط_افتراضي_فاليداتيون_ليفيل` | `hl7apy.set_default_validation_level` | دالة |
| `هل_7_ابي_ضبط_افتراضي_فيرسيون` | `hl7apy.set_default_version` | دالة |
| `هل_7_ابي_ضبط_افتراضي_ينكودينج_تشارس` | `hl7apy.set_default_encoding_chars` | دالة |
| `هل_7_ابي_ف_2_1_أساس_داتاتيبيس_CM` | `hl7apy.v2_1.base_datatypes.CM` | دالة |
| `هل_7_ابي_ف_2_1_أساس_داتاتيبيس_ID` | `hl7apy.v2_1.base_datatypes.ID` | دالة |
| `هل_7_ابي_ف_2_1_جد` | `hl7apy.v2_1.find` | دالة |
| `هل_7_ابي_ف_2_1_جلب` | `hl7apy.v2_1.get` | دالة |
| `هل_7_ابي_ف_2_1_جلب_أساس_داتاتيبيس` | `hl7apy.v2_1.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_1_هل_أساس_داتاتيب` | `hl7apy.v2_1.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_2_جد` | `hl7apy.v2_2.find` | دالة |
| `هل_7_ابي_ف_2_2_جلب` | `hl7apy.v2_2.get` | دالة |
| `هل_7_ابي_ف_2_2_جلب_أساس_داتاتيبيس` | `hl7apy.v2_2.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_2_هل_أساس_داتاتيب` | `hl7apy.v2_2.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_3_1_جد` | `hl7apy.v2_3_1.find` | دالة |
| `هل_7_ابي_ف_2_3_1_جلب` | `hl7apy.v2_3_1.get` | دالة |
| `هل_7_ابي_ف_2_3_1_جلب_أساس_داتاتيبيس` | `hl7apy.v2_3_1.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_3_1_هل_أساس_داتاتيب` | `hl7apy.v2_3_1.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_3_جد` | `hl7apy.v2_3.find` | دالة |
| `هل_7_ابي_ف_2_3_جلب` | `hl7apy.v2_3.get` | دالة |
| `هل_7_ابي_ف_2_3_جلب_أساس_داتاتيبيس` | `hl7apy.v2_3.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_3_هل_أساس_داتاتيب` | `hl7apy.v2_3.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_4_جد` | `hl7apy.v2_4.find` | دالة |
| `هل_7_ابي_ف_2_4_جلب` | `hl7apy.v2_4.get` | دالة |
| `هل_7_ابي_ف_2_4_جلب_أساس_داتاتيبيس` | `hl7apy.v2_4.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_4_هل_أساس_داتاتيب` | `hl7apy.v2_4.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_5_1_جد` | `hl7apy.v2_5_1.find` | دالة |
| `هل_7_ابي_ف_2_5_1_جلب` | `hl7apy.v2_5_1.get` | دالة |
| `هل_7_ابي_ف_2_5_1_جلب_أساس_داتاتيبيس` | `hl7apy.v2_5_1.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_5_1_هل_أساس_داتاتيب` | `hl7apy.v2_5_1.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_5_جد` | `hl7apy.v2_5.find` | دالة |
| `هل_7_ابي_ف_2_5_جلب` | `hl7apy.v2_5.get` | دالة |
| `هل_7_ابي_ف_2_5_جلب_أساس_داتاتيبيس` | `hl7apy.v2_5.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_5_هل_أساس_داتاتيب` | `hl7apy.v2_5.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_6_أساس_داتاتيبيس_ST` | `hl7apy.v2_6.base_datatypes.ST` | دالة |
| `هل_7_ابي_ف_2_6_جد` | `hl7apy.v2_6.find` | دالة |
| `هل_7_ابي_ف_2_6_جلب` | `hl7apy.v2_6.get` | دالة |
| `هل_7_ابي_ف_2_6_جلب_أساس_داتاتيبيس` | `hl7apy.v2_6.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_6_هل_أساس_داتاتيب` | `hl7apy.v2_6.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_FT` | `hl7apy.v2_7.base_datatypes.FT` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_GTS` | `hl7apy.v2_7.base_datatypes.GTS` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_ID` | `hl7apy.v2_7.base_datatypes.ID` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_IS` | `hl7apy.v2_7.base_datatypes.IS` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_SNM` | `hl7apy.v2_7.base_datatypes.SNM` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_ST` | `hl7apy.v2_7.base_datatypes.ST` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_TX` | `hl7apy.v2_7.base_datatypes.TX` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_تيكستوال_بيانات_نوع` | `hl7apy.v2_7.base_datatypes.TextualDataType` | دالة |
| `هل_7_ابي_ف_2_7_أساس_داتاتيبيس_تيكستوال_بيانات_نوع_إلى_ير_7` | `hl7apy.v2_7.base_datatypes.TextualDataType.to_er7` | دالة |
| `هل_7_ابي_ف_2_7_جد` | `hl7apy.v2_7.find` | دالة |
| `هل_7_ابي_ف_2_7_جلب` | `hl7apy.v2_7.get` | دالة |
| `هل_7_ابي_ف_2_7_جلب_أساس_داتاتيبيس` | `hl7apy.v2_7.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_7_هل_أساس_داتاتيب` | `hl7apy.v2_7.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_8_1_جد` | `hl7apy.v2_8_1.find` | دالة |
| `هل_7_ابي_ف_2_8_1_جلب` | `hl7apy.v2_8_1.get` | دالة |
| `هل_7_ابي_ف_2_8_1_جلب_أساس_داتاتيبيس` | `hl7apy.v2_8_1.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_8_1_هل_أساس_داتاتيب` | `hl7apy.v2_8_1.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_8_2_جد` | `hl7apy.v2_8_2.find` | دالة |
| `هل_7_ابي_ف_2_8_2_جلب` | `hl7apy.v2_8_2.get` | دالة |
| `هل_7_ابي_ف_2_8_2_جلب_أساس_داتاتيبيس` | `hl7apy.v2_8_2.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_8_2_هل_أساس_داتاتيب` | `hl7apy.v2_8_2.is_base_datatype` | دالة |
| `هل_7_ابي_ف_2_8_جد` | `hl7apy.v2_8.find` | دالة |
| `هل_7_ابي_ف_2_8_جلب` | `hl7apy.v2_8.get` | دالة |
| `هل_7_ابي_ف_2_8_جلب_أساس_داتاتيبيس` | `hl7apy.v2_8.get_base_datatypes` | دالة |
| `هل_7_ابي_ف_2_8_هل_أساس_داتاتيب` | `hl7apy.v2_8.is_base_datatype` | دالة |
| `هل_7_ابي_فاكتوريس_تاريخ_فاكتوري` | `hl7apy.factories.date_factory` | دالة |
| `هل_7_ابي_فاكتوريس_تاريخ_ووقت_فاكتوري` | `hl7apy.factories.datetime_factory` | دالة |
| `هل_7_ابي_فاكتوريس_تسلسل_يد_فاكتوري` | `hl7apy.factories.sequence_id_factory` | دالة |
| `هل_7_ابي_فاكتوريس_تيميستامب_فاكتوري` | `hl7apy.factories.timestamp_factory` | دالة |
| `هل_7_ابي_فاكتوريس_داتاتيب_فاكتوري` | `hl7apy.factories.datatype_factory` | دالة |
| `هل_7_ابي_فاكتوريس_نوميريك_فاكتوري` | `hl7apy.factories.numeric_factory` | دالة |
| `هل_7_ابي_فاليداتيون_فاليداتور` | `hl7apy.validation.Validator` | دالة |
| `هل_7_ابي_فاليداتيون_فاليداتور_فاليدات` | `hl7apy.validation.Validator.validate` | دالة |
| `هل_7_ابي_فاليداتيون_فاليداتور_هل_توليرانت` | `hl7apy.validation.Validator.is_tolerant` | دالة |
| `هل_7_ابي_فاليداتيون_فاليداتور_هل_صارم` | `hl7apy.validation.Validator.is_strict` | دالة |
| `هل_7_ابي_فاليداتيون_فاليداتور_هل_كويت` | `hl7apy.validation.Validator.is_quiet` | دالة |
| `هل_7_ابي_كور_جمّع` | `hl7apy.core.Group` | دالة |
| `هل_7_ابي_كور_جمّع_أضف_جمّع` | `hl7apy.core.Group.add_group` | دالة |
| `هل_7_ابي_كور_جمّع_أضف_سيجمينت` | `hl7apy.core.Group.add_segment` | دالة |
| `هل_7_ابي_كور_جمّع_بارس_تشيلد` | `hl7apy.core.Group.parse_child` | دالة |
| `هل_7_ابي_كور_جمّع_بارس_تشيلدرين` | `hl7apy.core.Group.parse_children` | دالة |
| `هل_7_ابي_كور_جمّع_جد_تشيلد_ريفيرينك` | `hl7apy.core.Group.find_child_reference` | دالة |
| `هل_7_ابي_كور_سوب_كومبونينت` | `hl7apy.core.SubComponent` | دالة |
| `هل_7_ابي_كور_سوب_كومبونينت_أضف` | `hl7apy.core.SubComponent.add` | دالة |
| `هل_7_ابي_كور_سوب_كومبونينت_إلى_ير_7` | `hl7apy.core.SubComponent.to_er7` | دالة |
| `هل_7_ابي_كور_سوبورت_كومبليكس_بيانات_نوع` | `hl7apy.core.SupportComplexDataType` | دالة |
| `هل_7_ابي_كور_سوبورت_كومبليكس_بيانات_نوع_جد_تشيلد_ريفيرينك` | `hl7apy.core.SupportComplexDataType.find_child_reference` | دالة |
| `هل_7_ابي_كور_سوبورت_كومبليكس_بيانات_نوع_هل_ونكنون` | `hl7apy.core.SupportComplexDataType.is_unknown` | دالة |
| `هل_7_ابي_كور_سيجمينت` | `hl7apy.core.Segment` | دالة |
| `هل_7_ابي_كور_سيجمينت_أضف` | `hl7apy.core.Segment.add` | دالة |
| `هل_7_ابي_كور_سيجمينت_أضف_فيلد` | `hl7apy.core.Segment.add_field` | دالة |
| `هل_7_ابي_كور_سيجمينت_إلى_ير_7` | `hl7apy.core.Segment.to_er7` | دالة |
| `هل_7_ابي_كور_سيجمينت_بارس_تشيلد` | `hl7apy.core.Segment.parse_child` | دالة |
| `هل_7_ابي_كور_سيجمينت_بارس_تشيلدرين` | `hl7apy.core.Segment.parse_children` | دالة |
| `هل_7_ابي_كور_سيجمينت_جد_تشيلد_ريفيرينك` | `hl7apy.core.Segment.find_child_reference` | دالة |
| `هل_7_ابي_كور_سيجمينت_هل_ز_يليمينت` | `hl7apy.core.Segment.is_z_element` | دالة |
| `هل_7_ابي_كور_فيلد` | `hl7apy.core.Field` | دالة |
| `هل_7_ابي_كور_فيلد_أضف` | `hl7apy.core.Field.add` | دالة |
| `هل_7_ابي_كور_فيلد_أضف_كومبونينت` | `hl7apy.core.Field.add_component` | دالة |
| `هل_7_ابي_كور_فيلد_إلى_ير_7` | `hl7apy.core.Field.to_er7` | دالة |
| `هل_7_ابي_كور_فيلد_بارس_تشيلد` | `hl7apy.core.Field.parse_child` | دالة |
| `هل_7_ابي_كور_فيلد_بارس_تشيلدرين` | `hl7apy.core.Field.parse_children` | دالة |
| `هل_7_ابي_كور_فيلد_جد_تشيلد_ريفيرينك` | `hl7apy.core.Field.find_child_reference` | دالة |
| `هل_7_ابي_كور_فيلد_هل_ز_يليمينت` | `hl7apy.core.Field.is_z_element` | دالة |
| `هل_7_ابي_كور_كان_بي_فاريس` | `hl7apy.core.CanBeVaries` | دالة |
| `هل_7_ابي_كور_كان_بي_فاريس_هل_ونكنون` | `hl7apy.core.CanBeVaries.is_unknown` | دالة |
| `هل_7_ابي_كور_كومبونينت` | `hl7apy.core.Component` | دالة |
| `هل_7_ابي_كور_كومبونينت_أضف` | `hl7apy.core.Component.add` | دالة |
| `هل_7_ابي_كور_كومبونينت_أضف_سوبكومبونينت` | `hl7apy.core.Component.add_subcomponent` | دالة |
| `هل_7_ابي_كور_كومبونينت_بارس_تشيلد` | `hl7apy.core.Component.parse_child` | دالة |
| `هل_7_ابي_كور_كومبونينت_بارس_تشيلدرين` | `hl7apy.core.Component.parse_children` | دالة |
| `هل_7_ابي_كور_ميساج` | `hl7apy.core.Message` | دالة |
| `هل_7_ابي_كور_ميساج_إلى_ملب` | `hl7apy.core.Message.to_mllp` | دالة |
| `هل_7_ابي_كور_ميساج_بارس_تشيلدرين` | `hl7apy.core.Message.parse_children` | دالة |
| `هل_7_ابي_كور_ميساج_جد_تشيلد_ريفيرينك` | `hl7apy.core.Message.find_child_reference` | دالة |
| `هل_7_ابي_كور_ميساج_هل_ز_يليمينت` | `hl7apy.core.Message.is_z_element` | دالة |
| `هل_7_ابي_كور_هل_أساس_داتاتيب` | `hl7apy.core.is_base_datatype` | دالة |
| `هل_7_ابي_كور_يليمينت` | `hl7apy.core.Element` | دالة |
| `هل_7_ابي_كور_يليمينت_أضف` | `hl7apy.core.Element.add` | دالة |
| `هل_7_ابي_كور_يليمينت_إلى_ير_7` | `hl7apy.core.Element.to_er7` | دالة |
| `هل_7_ابي_كور_يليمينت_بارس_تشيلد` | `hl7apy.core.Element.parse_child` | دالة |
| `هل_7_ابي_كور_يليمينت_بارس_تشيلدرين` | `hl7apy.core.Element.parse_children` | دالة |
| `هل_7_ابي_كور_يليمينت_بروكسي` | `hl7apy.core.ElementProxy` | دالة |
| `هل_7_ابي_كور_يليمينت_جد_تشيلد_ريفيرينك` | `hl7apy.core.Element.find_child_reference` | دالة |
| `هل_7_ابي_كور_يليمينت_ضبط_بارينت_إلى_ترافيرسال` | `hl7apy.core.Element.set_parent_to_traversal` | دالة |
| `هل_7_ابي_كور_يليمينت_فاليدات` | `hl7apy.core.Element.validate` | دالة |
| `هل_7_ابي_كور_يليمينت_فيندير` | `hl7apy.core.ElementFinder` | دالة |
| `هل_7_ابي_كور_يليمينت_فيندير_جلب_ستروكتور` | `hl7apy.core.ElementFinder.get_structure` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة` | `hl7apy.core.ElementList` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_أدرج` | `hl7apy.core.ElementList.insert` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_ألحق` | `hl7apy.core.ElementList.append` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_إنشاء_يليمينت` | `hl7apy.core.ElementList.create_element` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_احذف` | `hl7apy.core.ElementList.remove` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_احذف_حسب_اسم` | `hl7apy.core.ElementList.remove_by_name` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_اسحب` | `hl7apy.core.ElementList.pop` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_تشيلد_عند_فهرس` | `hl7apy.core.ElementList.child_at_index` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_جلب` | `hl7apy.core.ElementList.get` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_جلب_تشيلدرين` | `hl7apy.core.ElementList.get_children` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_جلب_ورديريد_تشيلدرين` | `hl7apy.core.ElementList.get_ordered_children` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_ريبلاك_تشيلد` | `hl7apy.core.ElementList.replace_child` | دالة |
| `هل_7_ابي_كور_يليمينت_قائمة_ضبط` | `hl7apy.core.ElementList.set` | دالة |
| `هل_7_ابي_كور_يليمينت_هل_ز_يليمينت` | `hl7apy.core.Element.is_z_element` | دالة |
| `هل_7_ابي_كور_يليمينت_هل_ناميد` | `hl7apy.core.Element.is_named` | دالة |
| `هل_7_ابي_كور_يليمينت_هل_ونكنون` | `hl7apy.core.Element.is_unknown` | دالة |
| `هل_7_ابي_كونستس_MLLP_ينكودينج_CHARS` | `hl7apy.consts.MLLP_ENCODING_CHARS` | دالة |
| `هل_7_ابي_كونستس_فاليداتيون_LEVEL` | `hl7apy.consts.VALIDATION_LEVEL` | دالة |
| `هل_7_ابي_ملب_MLLP_ريكويست_هاندلير` | `hl7apy.mllp.MLLPRequestHandler` | دالة |
| `هل_7_ابي_ملب_MLLP_ريكويست_هاندلير_سيتوب` | `hl7apy.mllp.MLLPRequestHandler.setup` | دالة |
| `هل_7_ابي_ملب_MLLP_ريكويست_هاندلير_هاندل` | `hl7apy.mllp.MLLPRequestHandler.handle` | دالة |
| `هل_7_ابي_ملب_MLLP_سيرفير` | `hl7apy.mllp.MLLPServer` | دالة |
| `هل_7_ابي_ملب_مجرد_خطأ_هاندلير` | `hl7apy.mllp.AbstractErrorHandler` | دالة |
| `هل_7_ابي_ملب_مجرد_خطأ_هاندلير_ريبلي` | `hl7apy.mllp.AbstractErrorHandler.reply` | دالة |
| `هل_7_ابي_ملب_مجرد_هاندلير` | `hl7apy.mllp.AbstractHandler` | دالة |
| `هل_7_ابي_ملب_مجرد_هاندلير_ريبلي` | `hl7apy.mllp.AbstractHandler.reply` | دالة |
| `هل_7_ابي_ملب_ونسوبورتيد_ميساج_نوع` | `hl7apy.mllp.UnsupportedMessageType` | دالة |
| `هل_7_ابي_ملب_ينفاليد_HL_7_ميساج` | `hl7apy.mllp.InvalidHL7Message` | دالة |
| `هل_7_ابي_وتيلس_تشيك_تاريخ` | `hl7apy.utils.check_date` | دالة |
| `هل_7_ابي_وتيلس_تشيك_تاريخ_ووقت` | `hl7apy.utils.check_datetime` | دالة |
| `هل_7_ابي_وتيلس_تشيك_تيميستامب` | `hl7apy.utils.check_timestamp` | دالة |
| `هل_7_ابي_وتيلس_جلب_تاريخ_معلومات` | `hl7apy.utils.get_date_info` | دالة |
| `هل_7_ابي_وتيلس_جلب_تاريخ_ووقت_معلومات` | `hl7apy.utils.get_datetime_info` | دالة |
| `هل_7_ابي_وتيلس_جلب_تيميستامب_معلومات` | `hl7apy.utils.get_timestamp_info` | دالة |
| `هل_7_ابي_وتيلس_يتيريتيمس` | `hl7apy.utils.iteritems` | دالة |
| `هل_7_ابي_يكسيبتيونس_HL_7_ابي_استثناء` | `hl7apy.exceptions.HL7apyException` | دالة |
| `هل_7_ابي_يكسيبتيونس_أقصى_تشيلد_حد_ريتشيد` | `hl7apy.exceptions.MaxChildLimitReached` | دالة |
| `هل_7_ابي_يكسيبتيونس_أقصى_طول_ريتشيد` | `hl7apy.exceptions.MaxLengthReached` | دالة |
| `هل_7_ابي_يكسيبتيونس_بارسير_خطأ` | `hl7apy.exceptions.ParserError` | دالة |
| `هل_7_ابي_يكسيبتيونس_تشيلد_نوت_فاليد` | `hl7apy.exceptions.ChildNotValid` | دالة |
| `هل_7_ابي_يكسيبتيونس_تشيلد_نوت_فاوند` | `hl7apy.exceptions.ChildNotFound` | دالة |
| `هل_7_ابي_يكسيبتيونس_فاليداتيون_خطأ` | `hl7apy.exceptions.ValidationError` | دالة |
| `هل_7_ابي_يكسيبتيونس_فاليداتيون_وارنينج` | `hl7apy.exceptions.ValidationWarning` | دالة |
| `هل_7_ابي_يكسيبتيونس_ليجاسي_ميساج_بروفيل` | `hl7apy.exceptions.LegacyMessageProfile` | دالة |
| `هل_7_ابي_يكسيبتيونس_ميساج_بروفيل_نوت_فاوند` | `hl7apy.exceptions.MessageProfileNotFound` | دالة |
| `هل_7_ابي_يكسيبتيونس_وبيراتيون_نوت_الويد` | `hl7apy.exceptions.OperationNotAllowed` | دالة |
| `هل_7_ابي_يكسيبتيونس_ونسوبورتيد_فيرسيون` | `hl7apy.exceptions.UnsupportedVersion` | دالة |
| `هل_7_ابي_يكسيبتيونس_ونكنون_فاليداتيون_ليفيل` | `hl7apy.exceptions.UnknownValidationLevel` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_اسم` | `hl7apy.exceptions.InvalidName` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_بيانات_نوع` | `hl7apy.exceptions.InvalidDataType` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_تاريخ_فورمات` | `hl7apy.exceptions.InvalidDateFormat` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_تاريخ_وفسيت` | `hl7apy.exceptions.InvalidDateOffset` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_ميكروسيكوندس_بريسيسيون` | `hl7apy.exceptions.InvalidMicrosecondsPrecision` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_هيغليغت_مدى` | `hl7apy.exceptions.InvalidHighlightRange` | دالة |
| `هل_7_ابي_يكسيبتيونس_ينفاليد_ينكودينج_تشارس` | `hl7apy.exceptions.InvalidEncodingChars` | دالة |
| `هل_7_ابي_افتراضي_فيرسيون` | `hl7apy.DEFAULT_VERSION` | ثابت |
| `هل_7_ابي_بارسير_N_SEPS` | `hl7apy.parser.N_SEPS` | ثابت |
| `هل_7_ابي_بارسير_N_SEPS_27` | `hl7apy.parser.N_SEPS_27` | ثابت |
| `هل_7_ابي_كونستس_MLLP_ينكودينج_CHARS_CR` | `hl7apy.consts.MLLP_ENCODING_CHARS.CR` | ثابت |
| `هل_7_ابي_كونستس_MLLP_ينكودينج_CHARS_EB` | `hl7apy.consts.MLLP_ENCODING_CHARS.EB` | ثابت |
| `هل_7_ابي_كونستس_MLLP_ينكودينج_CHARS_SB` | `hl7apy.consts.MLLP_ENCODING_CHARS.SB` | ثابت |
| `هل_7_ابي_كونستس_N_SEPS` | `hl7apy.consts.N_SEPS` | ثابت |
| `هل_7_ابي_كونستس_N_SEPS_27` | `hl7apy.consts.N_SEPS_27` | ثابت |
| `هل_7_ابي_كونستس_افتراضي_فيرسيون` | `hl7apy.consts.DEFAULT_VERSION` | ثابت |
| `هل_7_ابي_كونستس_فاليداتيون_LEVEL_QUIET` | `hl7apy.consts.VALIDATION_LEVEL.QUIET` | ثابت |
| `هل_7_ابي_كونستس_فاليداتيون_LEVEL_توليرانت` | `hl7apy.consts.VALIDATION_LEVEL.TOLERANT` | ثابت |
| `هل_7_ابي_كونستس_فاليداتيون_LEVEL_صارم` | `hl7apy.consts.VALIDATION_LEVEL.STRICT` | ثابت |
