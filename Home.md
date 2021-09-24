<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سلکت به صورت شخصی سازی شده</title>
    <link rel="stylesheet" href="custom-select.css">
</head>

<body dir="rtl" style="background-color: #f5f5f5">

    <style>
        .main {
            width: 50%;
            height: 500px;
            background-color: #fff;
            margin: 0 auto;
            padding: 15px;
            border-radius: 7px;
        }

        .select-wrapper {
            width: 300px;
            margin: 0 auto;
            margin-bottom: 10px !important;
        }
    </style>
    <div class="main">
        <div class="select-wrapper">
            <h3>سلکت با امکان جست و جو  :</h3>
            <div class="custom-select" title="انتخاب شهر ..." data-search-box='true'>
                <select>
                    <option value="0">انتخاب همه شهر ها</option>
                    <option value="1">شیراز</option>
                    <option value="2">تهران</option>
                    <option value="3">اراک</option>
                    <option value="4">ساوه</option>
                    <option value="5">هرمزگان</option>
                    <option value="6">بوشهر</option>
                    <option value="7">قم</option>
                    <option value="8">مشهد</option>
                    <option value="9">اصفهان</option>
                    <option value="10">همدان</option>
                    <option value="11">یزد</option>
                    <option value="12">کرمانشاه</option>
                    <option value="13">اهواز</option>
                </select>
            </div>
        </div>
        <div class="select-wrapper">
            <div class="custom-select" title="دسته بندی شغلی" data-search-box='true'>
                <select>
                    <option value="0">همه دسته بندی ها</option>
                    <option selected="selected" value="1">برنامه نویس وب</option>
                    <option value="2">طراح سایت</option>
                    <option value="3">گرافیست</option>
                    <option value="4">تایپیست</option>
                    <option value="5">کارمند بانک </option>
                    <option value="6">نجار</option>
                    <option value="7">فروش و بازار یابی</option>
                    <option value="8">اداری</option>
                    <option value="9">مالی و حسابداری</option>
                    <option value="10">طراحی</option>
                    <option value="11">مهندسی برق</option>
                    <option value="12">دکوراسیون داخلی</option>
                    <option value="13">مهندسی کامپیوتر</option>
                </select>
            </div>
        <div class="select-wrapper">
            <h3>سلکت بدون امکان جست و جو :</h3>
            <div class="custom-select" title="جنسیت" data-search-box='false'>
                <select>
                    <option selected value="0">خانم</option>
                    <option value="1">آقا</option>
                </select>
            </div>
        </div>
    </div>

    <script src="custom-select.js"></script>
</body>

</html>
