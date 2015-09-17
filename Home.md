using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using FL.Class;

namespace FL.Helper
{
    public static class GMDKHelper
    {
        #region Get Ten days & FuFirst

        /// <summary>
        /// 取得奇遁 旬&符首
        /// </summary>
        /// <param name="model"></param>
        /// <param name="mode"></param>
        public static void GetTenDaysFuFirst(ref EightTextClass model)
        {
            string tdStr = string.Empty;
            switch (model.typeMode)
            {
                case "Y":
                    tdStr = model.LabelE1 + model.LabelE2;
                    break;
                case "M":
                    tdStr = model.LabelE3 + model.LabelE4;
                    break;
                case "D":
                    tdStr = model.LabelE5 + model.LabelE6;
                    break;
                case "H":
                    tdStr = model.LabelE7 + model.LabelE8;
                    break;
            }

            if (tdStr == "甲子" || tdStr == "乙丑" || tdStr == "丙寅" || tdStr == "丁卯" || tdStr == "戊辰" ||
                tdStr == "己巳" || tdStr == "庚午" || tdStr == "辛未" || tdStr == "壬申" || tdStr == "癸酉")
            {
                model.LabelTenDay = "子";
                model.LabelFuFirst = "戊";
            }
            else if (tdStr == "甲戌" || tdStr == "乙亥" || tdStr == "丙子" || tdStr == "丁丑" || tdStr == "戊寅" ||
                tdStr == "己卯" || tdStr == "庚辰" || tdStr == "辛巳" || tdStr == "壬午" || tdStr == "癸未")
            {
                model.LabelTenDay = "戌";
                model.LabelFuFirst = "己";
            }
            else if (tdStr == "甲申" || tdStr == "乙酉" || tdStr == "丙戌" || tdStr == "丁亥" || tdStr == "戊子" ||
                tdStr == "己丑" || tdStr == "庚寅" || tdStr == "辛卯" || tdStr == "壬辰" || tdStr == "癸巳")
            {
                model.LabelTenDay = "申";
                model.LabelFuFirst = "庚";
            }
            else if (tdStr == "甲午" || tdStr == "乙未" || tdStr == "丙申" || tdStr == "丁酉" || tdStr == "戊戌" ||
                tdStr == "己亥" || tdStr == "庚子" || tdStr == "辛丑" || tdStr == "壬寅" || tdStr == "癸卯")
            {
                model.LabelTenDay = "午";
                model.LabelFuFirst = "辛";
            }
            else if (tdStr == "甲辰" || tdStr == "乙巳" || tdStr == "丙午" || tdStr == "丁未" || tdStr == "戊申" ||
                tdStr == "己酉" || tdStr == "庚戌" || tdStr == "辛亥" || tdStr == "壬子" || tdStr == "癸丑")
            {
                model.LabelTenDay = "辰";
                model.LabelFuFirst = "壬";
            }
            else if (tdStr == "甲寅" || tdStr == "乙卯" || tdStr == "丙辰" || tdStr == "丁巳" || tdStr == "戊午" ||
                tdStr == "己未" || tdStr == "庚申" || tdStr == "辛酉" || tdStr == "壬戌" || tdStr == "癸亥")
            {
                model.LabelTenDay = "寅";
                model.LabelFuFirst = "癸";
            }
        }

        #endregion

        #region Get DPlate & TPlate

        /// <summary>
        /// 取得奇遁地盤天干
        /// </summary>
        /// <param name="model"></param>
        public static void GetDPlate(ref EightTextClass model)
        {
            int iBureauNumber = int.Parse(model.ddlBureauNumber);
            int iFuFirst = EightTextHelper.GetTNum("戊");

            for (int i = 1; i <= 9; i++)
            {
                if (iBureauNumber == 1)
                    model.LabelDPlate1 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 2)
                    model.LabelDPlate2 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 3)
                    model.LabelDPlate3 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 4)
                    model.LabelDPlate4 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 5)
                    model.LabelDPlate5 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 6)
                    model.LabelDPlate6 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 7)
                    model.LabelDPlate7 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 8)
                    model.LabelDPlate8 = EightTextHelper.GetT(iFuFirst.ToString());
                else if (iBureauNumber == 9)
                    model.LabelDPlate9 = EightTextHelper.GetT(iFuFirst.ToString());

                if (model.ddlYinYang == "1")
                {
                    if (iBureauNumber == 9)
                        iBureauNumber = 1;
                    else
                        iBureauNumber++;
                }
                else
                {
                    if (iBureauNumber == 1)
                        iBureauNumber = 9;
                    else
                        iBureauNumber--;
                }

                if (iFuFirst == 10)
                    iFuFirst = 4;
                else if (iFuFirst == 4)
                    iFuFirst = 3;
                else if (iFuFirst == 3)
                    iFuFirst = 2;
                else if (iFuFirst == 2)
                    iFuFirst = 5;
                else
                    iFuFirst++;
            }

            //取得奇遁地盤中宮寄於坤宮
            model.LabelDPlate2 += model.LabelDPlate5;
        }

        /// <summary>
        /// 取得奇遁天盤天干
        /// </summary>
        /// <param name="model"></param>
        public static void GetTPlate(ref EightTextClass model)
        {
            string tRadomStr = string.Empty, tRadomStr2 = string.Empty, tdStr = string.Empty;

            switch (model.typeMode)
            {
                case "Y":
                    tdStr = model.LabelE1;
                    break;
                case "M":
                    tdStr = model.LabelE3;
                    break;
                case "D":
                    tdStr = model.LabelE5;
                    break;
                case "H":
                    tdStr = model.LabelE7;
                    break;
            }

            #region mode 盤天干順序(年月日時干)
            
            if (tdStr == model.LabelDPlate1)
                tRadomStr = "1,8,3,4,9,2,7,6";
            else if (model.LabelDPlate2.Contains(tdStr))
                tRadomStr = "2,7,6,1,8,3,4,9";
            else if (tdStr == model.LabelDPlate3)
                tRadomStr = "3,4,9,2,7,6,1,8";
            else if (tdStr == model.LabelDPlate4)
                tRadomStr = "4,9,2,7,6,1,8,3";
            else if (tdStr == model.LabelDPlate6)
                tRadomStr = "6,1,8,3,4,9,2,7";
            else if (tdStr == model.LabelDPlate7)
                tRadomStr = "7,6,1,8,3,4,9,2";
            else if (tdStr == model.LabelDPlate8)
                tRadomStr = "8,3,4,9,2,7,6,1";
            else if (tdStr == model.LabelDPlate9)
                tRadomStr = "9,2,7,6,1,8,3,4";

            #endregion

            #region 依符首佈天盤干順序

            if (model.LabelFuFirst == model.LabelDPlate1)
                tRadomStr2 = "1,8,3,4,9,2,7,6";
            else if (model.LabelDPlate2.Contains(model.LabelFuFirst))
                tRadomStr2 = "2,7,6,1,8,3,4,9";
            else if (model.LabelFuFirst == model.LabelDPlate3)
                tRadomStr2 = "3,4,9,2,7,6,1,8";
            else if (model.LabelFuFirst == model.LabelDPlate4)
                tRadomStr2 = "4,9,2,7,6,1,8,3";
            else if (model.LabelFuFirst == model.LabelDPlate6)
                tRadomStr2 = "6,1,8,3,4,9,2,7";
            else if (model.LabelFuFirst == model.LabelDPlate7)
                tRadomStr2 = "7,6,1,8,3,4,9,2";
            else if (model.LabelFuFirst == model.LabelDPlate8)
                tRadomStr2 = "8,3,4,9,2,7,6,1";
            else if (model.LabelFuFirst == model.LabelDPlate9)
                tRadomStr2 = "9,2,7,6,1,8,3,4";

            #endregion

            #region 取得奇遁天盤天干

            string[] tRadomAry = tRadomStr.Split(',');
            
            foreach (var tRadom in tRadomAry)
            {
                string[] tRadomAry2 = tRadomStr2.Split(',');

                if (tRadom == "1")
                    model.LabelTPlate1 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "2")
                    model.LabelTPlate2 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "3")
                    model.LabelTPlate3 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "4")
                    model.LabelTPlate4 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "6")
                    model.LabelTPlate6 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "7")
                    model.LabelTPlate7 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "8")
                    model.LabelTPlate8 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "9")
                    model.LabelTPlate9 = GetTPlateText(tRadomAry2[0], model);

                if (tRadomStr2.Length > 1)
                    tRadomStr2 = tRadomStr2.Substring(2, tRadomStr2.Length - 2);
            }

            #endregion

            #region 取得奇遁天盤中宮寄於哪一個天盤

            string d2Str = model.LabelDPlate2.Substring(0, 1);
            string d2Str2 = model.LabelDPlate2.Substring(1, 1);
            
            if (d2Str == model.LabelTPlate1)
                model.LabelTPlate1 += d2Str2;
            else if (d2Str == model.LabelTPlate2)
                model.LabelTPlate2 += d2Str2;
            else if (d2Str == model.LabelTPlate3)
                model.LabelTPlate3 += d2Str2;
            else if (d2Str == model.LabelTPlate4)
                model.LabelTPlate4 += d2Str2;
            else if (d2Str == model.LabelTPlate5)
                model.LabelTPlate5 += d2Str2;
            else if (d2Str == model.LabelTPlate6)
                model.LabelTPlate6 += d2Str2;
            else if (d2Str == model.LabelTPlate7)
                model.LabelTPlate7 += d2Str2;
            else if (d2Str == model.LabelTPlate8)
                model.LabelTPlate8 += d2Str2;
            else if (d2Str == model.LabelTPlate9)
                model.LabelTPlate9 += d2Str2;

            #endregion
        }

        /// <summary>
        /// 取得奇遁天盤天干文字
        /// </summary>
        /// <param name="tRadom"佈盤順序></param>
        /// <param name="model"></param>
        /// <returns></returns>
        private static string GetTPlateText(string tRadom, EightTextClass model)
        {
            string result = string.Empty;

            if (tRadom == "1")
                result = model.LabelDPlate1;
            else if (tRadom == "2")
                result = model.LabelDPlate2;
            else if (tRadom == "3")
                result = model.LabelDPlate3;
            else if (tRadom == "4")
                result = model.LabelDPlate4;
            else if (tRadom == "6")
                result = model.LabelDPlate6;
            else if (tRadom == "7")
                result = model.LabelDPlate7;
            else if (tRadom == "8")
                result = model.LabelDPlate8;
            else if (tRadom == "9")
                result = model.LabelDPlate9;

            return result;
        }

        #endregion

        #region Get Eight Door

        /// <summary>
        /// 取得奇遁八門
        /// </summary>
        /// <param name="model"></param>
        public static void GetEightDoor(ref EightTextClass model)
        {
            string tRadomStr = string.Empty, tRadomStr2 = string.Empty, tRadomStr3 = string.Empty, tdStr = string.Empty;

            switch (model.typeMode)
            {
                case "Y":
                    tdStr = model.LabelE2;
                    break;
                case "M":
                    tdStr = model.LabelE4;
                    break;
                case "D":
                    tdStr = model.LabelE6;
                    break;
                case "H":
                    tdStr = model.LabelE8;
                    break;
            };

            int iTenDay = EightTextHelper.GetDNum(model.LabelTenDay);//旬
            int iD = EightTextHelper.GetDNum(tdStr); //盤的地支
            string firstRun = string.Empty;

            #region 取得直使與八門佈法順序
            
            if (model.LabelFuFirst == model.LabelDPlate1)
            {
                model.LabelZhiShi = "一休";
                tRadomStr = "1,8,3,4,9,2,7,6";
                firstRun = "1";
            }
            else if (model.LabelFuFirst == model.LabelDPlate2.Substring(0, 1))
            {
                model.LabelZhiShi = "二死";
                tRadomStr = "2,7,6,1,8,3,4,9";
                firstRun = "2";
            }
            else if (model.LabelFuFirst == model.LabelDPlate3)
            {
                model.LabelZhiShi = "三傷";
                tRadomStr = "3,4,9,2,7,6,1,8";
                firstRun = "3";
            }
            else if (model.LabelFuFirst == model.LabelDPlate4)
            {
                model.LabelZhiShi = "四杜";
                tRadomStr = "4,9,2,7,6,1,8,3";
                firstRun = "4";
            }
            else if (model.LabelFuFirst == model.LabelDPlate5)
            {
                model.LabelZhiShi = "五死";
                tRadomStr = "2,7,6,1,8,3,4,9";
                firstRun = "5";
            }
            else if (model.LabelFuFirst == model.LabelDPlate6)
            {
                model.LabelZhiShi = "六開";
                tRadomStr = "6,1,8,3,4,9,2,7";
                firstRun = "6";
            }
            else if (model.LabelFuFirst == model.LabelDPlate7)
            {
                model.LabelZhiShi = "七驚";
                tRadomStr = "7,6,1,8,3,4,9,2";
                firstRun = "7";
            }
            else if (model.LabelFuFirst == model.LabelDPlate8)
            {
                model.LabelZhiShi = "八生";
                tRadomStr = "8,3,4,9,2,7,6,1";
                firstRun = "8";
            }
            else if (model.LabelFuFirst == model.LabelDPlate9)
            {
                model.LabelZhiShi = "九景";
                tRadomStr = "9,2,7,6,1,8,3,4";
                firstRun = "9";
            }

            #endregion

            #region 取得八門佈地支基本盤的順序

            switch (firstRun)
            {
                case "1":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "1,2,3,4,5,6,7,8,9";
                    else
                        tRadomStr2 = "1,9,8,7,6,5,7,3,2";
                    break;
                case "2":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "2,3,4,5,6,7,8,9,1";
                    else
                        tRadomStr2 = "2,1,9,8,7,6,5,4,3";
                    break;
                case "3":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "3,4,5,6,7,8,9,1,2";
                    else
                        tRadomStr2 = "3,2,1,9,8,7,6,5,4";
                    break;
                case "4":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "4,5,6,7,8,9,1,2,3";
                    else
                        tRadomStr2 = "4,3,2,1,9,8,7,6,5";
                    break;
                case "5":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "5,6,7,8,9,1,2,3,4";
                    else
                        tRadomStr2 = "5,4,3,2,1,9,8,7,6";
                    break;
                case "6":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "6,7,8,9,1,2,3,4,5";
                    else
                        tRadomStr2 = "6,5,4,3,2,1,9,8,7";
                    break;
                case "7":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "7,8,9,1,2,3,4,5,6";
                    else
                        tRadomStr2 = "7,6,5,4,3,2,1,9,8";
                    break;
                case "8":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "8,9,1,2,3,4,5,6,7";
                    else
                        tRadomStr2 = "8,7,6,5,4,3,2,1,9";
                    break;
                case "9":
                    if (model.ddlYinYang == "1")
                        tRadomStr2 = "9,1,2,3,4,5,6,7,8";
                    else
                        tRadomStr2 = "9,8,7,6,5,4,3,2,1";
                    break;
            }

            #endregion

            #region 由旬開始佈地支基本盤到 盤的地支即為起始佈八門的宮位(陽局順佈,陰局逆佈)

            for (int i = 1; i <= 12; i++)
            {
                if (iTenDay == iD)
                {
                    string[] tRadomStr2Ary = tRadomStr2.Split(',');

                    if (tRadomStr2Ary[0] == "1")
                        tRadomStr3 = "1,8,3,4,9,2,7,6";
                    else if (tRadomStr2Ary[0] == "2" || tRadomStr2Ary[0] == "5")
                        tRadomStr3 = "2,7,6,1,8,3,4,9";
                    else if (tRadomStr2Ary[0] == "3")
                        tRadomStr3 = "3,4,9,2,7,6,1,8";
                    else if (tRadomStr2Ary[0] == "4")
                        tRadomStr3 = "4,9,2,7,6,1,8,3";
                    else if (tRadomStr2Ary[0] == "6")
                        tRadomStr3 = "6,1,8,3,4,9,2,7";
                    else if (tRadomStr2Ary[0] == "7")
                        tRadomStr3 = "7,6,1,8,3,4,9,2";
                    else if (tRadomStr2Ary[0] == "8")
                        tRadomStr3 = "8,3,4,9,2,7,6,1";
                    else if (tRadomStr2Ary[0] == "9")
                        tRadomStr3 = "9,2,7,6,1,8,3,4";

                    break;
                }

                if (iTenDay == 12)
                    iTenDay = 1;
                else
                    iTenDay++;

                if (tRadomStr2.Length > 1)
                    tRadomStr2 = tRadomStr2.Substring(2, tRadomStr2.Length - 2);
            }

            #endregion

            #region 佈八門到指定位置
            
            string[] tRadomAry = tRadomStr3.Split(',');

            foreach (var tRadom in tRadomAry)
            {
                string[] tRadomAry2 = tRadomStr.Split(',');

                if (tRadom == "1")
                    model.LabelEightDoor1 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "2")
                    model.LabelEightDoor2 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "3")
                    model.LabelEightDoor3 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "4")
                    model.LabelEightDoor4 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "6")
                    model.LabelEightDoor6 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "7")
                    model.LabelEightDoor7 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "8")
                    model.LabelEightDoor8 = GetEightDoorText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "9")
                    model.LabelEightDoor9 = GetEightDoorText(int.Parse(tRadomAry2[0]));

                if (tRadomStr.Length > 1)
                    tRadomStr = tRadomStr.Substring(2, tRadomStr.Length - 2);
            }

            #endregion
        }

        /// <summary>
        /// 取得奇遁八門文字
        /// </summary>
        /// <param name="num">八門宮數</param>
        /// <returns></returns>
        public static string GetEightDoorText(int num)
        {
            string result = string.Empty;

            switch (num)
            {
                case 1:
                    result = "休";
                    break;
                case 2:
                    result = "死";
                    break;
                case 3:
                    result = "傷";
                    break;
                case 4:
                    result = "杜";
                    break;
                case 5:
                    result = "中<br/>宮";
                    break;
                case 6:
                    result = "開";
                    break;
                case 7:
                    result = "驚";
                    break;
                case 8:
                    result = "生";
                    break;
                case 9:
                    result = "景";
                    break;
            }

            return result;
        }

        #endregion

        #region Get Nine Star

        /// <summary>
        /// 取得九星
        /// </summary>
        /// <param name="model"></param>
        public static void GetNineStar(ref EightTextClass model)
        {
            string tRadomStr = string.Empty, tRadomStr2 = string.Empty, tdStr = string.Empty;

            switch (model.typeMode)
            {
                case "Y":
                    tdStr = model.LabelE2;
                    break;
                case "M":
                    tdStr = model.LabelE4;
                    break;
                case "D":
                    tdStr = model.LabelE6;
                    break;
                case "H":
                    tdStr = model.LabelE8;
                    break;
            };

            #region 取得直符

            if (model.LabelFuFirst == model.LabelDPlate1)
            {
                model.LabelZhiFu = "天蓬";
                tRadomStr = "1,8,3,4,9,2,7,6";
            }
            else if (model.LabelFuFirst == model.LabelDPlate2.Substring(0, 1))
            {
                model.LabelZhiFu = "天芮";
                tRadomStr = "2,7,6,1,8,3,4,9";
            }
            else if (model.LabelFuFirst == model.LabelDPlate3)
            {
                model.LabelZhiFu = "天沖";
                tRadomStr = "3,4,9,2,7,6,1,8";
            }
            else if (model.LabelFuFirst == model.LabelDPlate4)
            {
                model.LabelZhiFu = "天輔";
                tRadomStr = "4,9,2,7,6,1,8,3";
            }
            else if (model.LabelFuFirst == model.LabelDPlate5)
            {
                model.LabelZhiFu = "天禽";
                tRadomStr = "2,7,6,1,8,3,4,9";
            }
            else if (model.LabelFuFirst == model.LabelDPlate6)
            {
                model.LabelZhiFu = "天心";
                tRadomStr = "6,1,8,3,4,9,2,7";
            }
            else if (model.LabelFuFirst == model.LabelDPlate7)
            {
                model.LabelZhiFu = "天柱";
                tRadomStr = "7,6,1,8,3,4,9,2";
            }
            else if (model.LabelFuFirst == model.LabelDPlate8)
            {
                model.LabelZhiFu = "天任";
                tRadomStr = "8,3,4,9,2,7,6,1";
            }
            else if (model.LabelFuFirst == model.LabelDPlate9)
            {
                model.LabelZhiFu = "天英";
                tRadomStr = "9,2,7,6,1,8,3,4";
            }

            #endregion

            #region 取得九星佈天盤順序

            if (model.LabelTPlate1.Contains(model.LabelFuFirst))
                tRadomStr2 = "1,8,3,4,9,2,7,6";
            else if (model.LabelTPlate2.Contains(model.LabelFuFirst))
                tRadomStr2 = "2,7,6,1,8,3,4,9";
            else if (model.LabelTPlate3.Contains(model.LabelFuFirst))
                tRadomStr2 = "3,4,9,2,7,6,1,8";
            else if (model.LabelTPlate4.Contains(model.LabelFuFirst))
                tRadomStr2 = "4,9,2,7,6,1,8,3";
            else if (model.LabelTPlate6.Contains(model.LabelFuFirst))
                tRadomStr2 = "6,1,8,3,4,9,2,7";
            else if (model.LabelTPlate7.Contains(model.LabelFuFirst))
                tRadomStr2 = "7,6,1,8,3,4,9,2";
            else if (model.LabelTPlate8.Contains(model.LabelFuFirst))
                tRadomStr2 = "8,3,4,9,2,7,6,1";
            else if (model.LabelTPlate9.Contains(model.LabelFuFirst))
                tRadomStr2 = "9,2,7,6,1,8,3,4";

            #endregion

            #region 佈九星到指定位置

            string[] tRadomAry = tRadomStr2.Split(',');

            foreach (var tRadom in tRadomAry)
            {
                string[] tRadomAry2 = tRadomStr.Split(',');

                if (tRadom == "1")
                    model.LabelNineStar1 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "2")
                    model.LabelNineStar2 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "3")
                    model.LabelNineStar3 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "4")
                    model.LabelNineStar4 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "6")
                    model.LabelNineStar6 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "7")
                    model.LabelNineStar7 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "8")
                    model.LabelNineStar8 = GetNineStarText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "9")
                    model.LabelNineStar9 = GetNineStarText(int.Parse(tRadomAry2[0]));

                if (tRadomStr.Length > 1)
                    tRadomStr = tRadomStr.Substring(2, tRadomStr.Length - 2);
            }

            #endregion
        }

        /// <summary>
        /// 取得奇遁九星文字
        /// </summary>
        /// <param name="num">九星宮數</param>
        /// <returns></returns>
        public static string GetNineStarText(int num)
        {
            string result = string.Empty;

            switch (num)
            {
                case 1:
                    result = "蓬";
                    break;
                case 2:
                    result = "芮";
                    break;
                case 3:
                    result = "沖";
                    break;
                case 4:
                    result = "輔";
                    break;
                case 5:
                    result = "禽";
                    break;
                case 6:
                    result = "心";
                    break;
                case 7:
                    result = "柱";
                    break;
                case 8:
                    result = "任";
                    break;
                case 9:
                    result = "英";
                    break;
            }

            return result;
        }

        #endregion

        #region Get Eight God

        /// <summary>
        /// 取得奇遁八神
        /// </summary>
        /// <param name="model"></param>
        public static void GetEightGod(ref EightTextClass model)
        {
            string tRadomStr = string.Empty, tRadomStr2 = string.Empty;
            tRadomStr = "1,2,3,4,5,6,7,8";

            #region 取得八神佈天盤順序

            if (model.LabelTPlate1.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "1,8,3,4,9,2,7,6";
                else
                    tRadomStr2 = "1,6,7,2,9,4,3,8";
            }
            else if (model.LabelTPlate2.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "2,7,6,1,8,3,4,9";
                else
                    tRadomStr2 = "2,9,4,3,8,1,6,7";
            }
            else if (model.LabelTPlate3.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "3,4,9,2,7,6,1,8";
                else
                    tRadomStr2 = "3,8,1,6,7,2,9,4";
            }
            else if (model.LabelTPlate4.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "4,9,2,7,6,1,8,3";
                else
                    tRadomStr2 = "4,3,8,1,6,7,2,9";
            }
            else if (model.LabelTPlate6.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "6,1,8,3,4,9,2,7";
                else
                    tRadomStr2 = "6,7,2,9,4,3,8,1";
            }
            else if (model.LabelTPlate7.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "7,6,1,8,3,4,9,2";
                else
                    tRadomStr2 = "7,2,9,4,3,8,1,6";
            }
            else if (model.LabelTPlate8.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "8,3,4,9,2,7,6,1";
                else
                    tRadomStr2 = "8,1,6,7,2,9,4,3";
            }
            else if (model.LabelTPlate9.Contains(model.LabelFuFirst))
            {
                if (model.ddlYinYang == "1")
                    tRadomStr2 = "9,2,7,6,1,8,3,4";
                else
                    tRadomStr2 = "9,4,3,8,1,6,7,2";
            }

            #endregion

            #region 佈八神到指定位置

            string[] tRadomAry = tRadomStr2.Split(',');

            foreach (var tRadom in tRadomAry)
            {
                string[] tRadomAry2 = tRadomStr.Split(',');

                if (tRadom == "1")
                    model.LabelEightGod1 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "2")
                    model.LabelEightGod2 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "3")
                    model.LabelEightGod3 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "4")
                    model.LabelEightGod4 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "6")
                    model.LabelEightGod6 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "7")
                    model.LabelEightGod7 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "8")
                    model.LabelEightGod8 = GetEightGodText(int.Parse(tRadomAry2[0]));
                else if (tRadom == "9")
                    model.LabelEightGod9 = GetEightGodText(int.Parse(tRadomAry2[0]));

                if (tRadomStr.Length > 1)
                    tRadomStr = tRadomStr.Substring(2, tRadomStr.Length - 2);
            }

            #endregion
        }

        /// <summary>
        /// 取得奇遁八神文字
        /// </summary>
        /// <param name="num"></param>
        /// <returns></returns>
        public static string GetEightGodText(int num)
        {
            string result = string.Empty;

            switch (num)
            {
                case 1:
                    result = "直符";
                    break;
                case 2:
                    result = "呈蛇";
                    break;
                case 3:
                    result = "太陰";
                    break;
                case 4:
                    result = "六合";
                    break;
                case 5:
                    result = "勾陳";
                    break;
                case 6:
                    result = "朱雀";
                    break;
                case 7:
                    result = "九地";
                    break;
                case 8:
                    result = "九天";
                    break;
            }

            return result;
        }

        #endregion

        #region Get Good God

        /// <summary>
        /// 取得三奇得使
        /// </summary>
        /// <param name="model"></param>
        public static void GetSanQiDeShi(ref EightTextClass model)
        {
            string dayQiStr = "日奇得使,";
            string monthQiStr = "月奇得使,";
            string starQiStr = "星奇得使,";

            if (model.LabelTPlate6.Contains("乙") || model.LabelDPlate6.Contains("乙"))
                model.LabelGMDKGoodGod6 += dayQiStr;
            else if (model.LabelTPlate9.Contains("乙") || model.LabelDPlate9.Contains("乙"))
                model.LabelGMDKGoodGod9 += dayQiStr;

            if (model.LabelTPlate1.Contains("丙") || model.LabelDPlate1.Contains("丙"))
                model.LabelGMDKGoodGod1 += monthQiStr;
            else if (model.LabelTPlate2.Contains("丙") || model.LabelDPlate2.Contains("丙"))
                model.LabelGMDKGoodGod2 += monthQiStr;

            if (model.LabelTPlate4.Contains("丁") || model.LabelDPlate4.Contains("丁"))
                model.LabelGMDKGoodGod4 += starQiStr;
            else if (model.LabelTPlate8.Contains("丁") || model.LabelDPlate8.Contains("丁"))
                model.LabelGMDKGoodGod8 += starQiStr;
        }

        /// <summary>
        /// 取得三奇升殿
        /// </summary>
        /// <param name="model"></param>
        public static void GetSanQiShengDian(ref EightTextClass model)
        {
            string dayQiStr = "乙奇升殿,";
            string monthQiStr = "丙奇升殿,";
            string starQiStr = "丁奇升殿,";

            if (model.LabelTPlate3.Contains("乙") || model.LabelDPlate3.Contains("乙"))
                model.LabelGMDKGoodGod3 += dayQiStr;

            if (model.LabelTPlate9.Contains("丙") || model.LabelDPlate9.Contains("丙"))
                model.LabelGMDKGoodGod9 += monthQiStr;

            if (model.LabelTPlate7.Contains("丁") || model.LabelDPlate7.Contains("丁"))
                model.LabelGMDKGoodGod7 += starQiStr;
        }

        /// <summary>
        /// 取得三奇旺相格
        /// </summary>
        /// <param name="model"></param>
        public static void GetSanQiWangXiang(ref EightTextClass model)
        {
            string dayQiStr = "日奇旺相,";
            string monthQiStr = "月奇旺相,";
            string starQiStr = "星奇旺相,";

            if (model.LabelTPlate1.Contains("乙") || model.LabelDPlate1.Contains("乙"))
                model.LabelGMDKGoodGod1 += dayQiStr;
            else if (model.LabelTPlate4.Contains("乙") || model.LabelDPlate4.Contains("乙"))
                model.LabelGMDKGoodGod4 += dayQiStr;

            if (model.LabelTPlate3.Contains("丙") || model.LabelDPlate3.Contains("丙"))
                model.LabelGMDKGoodGod3 += monthQiStr;
            else if (model.LabelTPlate4.Contains("丙") || model.LabelDPlate4.Contains("丙"))
                model.LabelGMDKGoodGod4 += monthQiStr;

            if (model.LabelTPlate4.Contains("丁") || model.LabelDPlate4.Contains("丁"))
                model.LabelGMDKGoodGod4 += starQiStr;
            else if (model.LabelTPlate9.Contains("丁") || model.LabelDPlate9.Contains("丁"))
                model.LabelGMDKGoodGod9 += starQiStr;
        }

        /// <summary>
        /// 取得天輔時(天赦時)
        /// </summary>
        /// <param name="model"></param>
        public static void GetTianFuShi(ref EightTextClass model)
        {
            if (((model.LabelE5 == "甲" || model.LabelE5 == "己") && model.LabelE7 == "己" && model.LabelE8 == "巳") ||
                ((model.LabelE5 == "乙" || model.LabelE5 == "庚") && model.LabelE7 == "甲" && model.LabelE8 == "申") ||
                ((model.LabelE5 == "丙" || model.LabelE5 == "辛") && model.LabelE7 == "甲" && model.LabelE8 == "午") ||
                ((model.LabelE5 == "丁" || model.LabelE5 == "壬") && model.LabelE7 == "甲" && model.LabelE8 == "辰") ||
                ((model.LabelE5 == "戊" || model.LabelE5 == "癸") && model.LabelE7 == "甲" && model.LabelE8 == "寅"))
            {
                model.LabelGMDKGoodGodOther += "天輔時,";
            }
        }

        /// <summary>
        /// 取得玉女守門時
        /// </summary>
        /// <param name="model"></param>
        public static void GetYuNuShouMenShi(ref EightTextClass model)
        {
            if ((model.LabelE7 == "庚" && model.LabelE8 == "午") || 
                (model.LabelE7 == "己" && model.LabelE8 == "卯") || 
                (model.LabelE7 == "戊" && model.LabelE8 == "子") || 
                (model.LabelE7 == "丁" && model.LabelE8 == "酉") ||
                (model.LabelE7 == "丙" && model.LabelE8 == "午") || 
                (model.LabelE7 == "乙" && model.LabelE8 == "卯"))
            {
                model.LabelGMDKGoodGodOther += "玉女守門時,";
            }
        }

        /// <summary>
        /// 取得天遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetTianDun(ref EightTextClass model)
        {
            string str = "天遁,";

            if (model.LabelEightDoor1 == "生" && model.LabelTPlate1.Contains("丙") && (model.LabelDPlate1.Contains("丁") || model.LabelDPlate1.Contains("戊")))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "生" && model.LabelTPlate2.Contains("丙") && (model.LabelDPlate2.Contains("丁") || model.LabelDPlate2.Contains("戊")))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "生" && model.LabelTPlate3.Contains("丙") && (model.LabelDPlate3.Contains("丁") || model.LabelDPlate3.Contains("戊")))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "生" && model.LabelTPlate4.Contains("丙") && (model.LabelDPlate4.Contains("丁") || model.LabelDPlate4.Contains("戊")))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "生" && model.LabelTPlate6.Contains("丙") && (model.LabelDPlate6.Contains("丁") || model.LabelDPlate6.Contains("戊")))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "生" && model.LabelTPlate7.Contains("丙") && (model.LabelDPlate7.Contains("丁") || model.LabelDPlate7.Contains("戊")))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "生" && model.LabelTPlate8.Contains("丙") && (model.LabelDPlate8.Contains("丁") || model.LabelDPlate8.Contains("戊")))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "生" && model.LabelTPlate9.Contains("丙") && (model.LabelDPlate9.Contains("丁") || model.LabelDPlate9.Contains("戊")))
                model.LabelGMDKGoodGod9 += str;
            else if (model.LabelEightDoor1 == "開" && model.LabelTPlate1.Contains("丙") && model.LabelDPlate1.Contains("戊"))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "開" && model.LabelTPlate2.Contains("丙") && model.LabelDPlate2.Contains("戊"))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "開" && model.LabelTPlate3.Contains("丙") && model.LabelDPlate3.Contains("戊"))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "開" && model.LabelTPlate4.Contains("丙") && model.LabelDPlate4.Contains("戊"))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "開" && model.LabelTPlate6.Contains("丙") && model.LabelDPlate6.Contains("戊"))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "開" && model.LabelTPlate7.Contains("丙") && model.LabelDPlate7.Contains("戊"))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "開" && model.LabelTPlate8.Contains("丙") && model.LabelDPlate8.Contains("戊"))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "開" && model.LabelTPlate9.Contains("丙") && model.LabelDPlate9.Contains("戊"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得地遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetDiDun(ref EightTextClass model)
        {
            string str = "地遁,";

            if (model.LabelEightDoor1 == "開" && model.LabelTPlate1.Contains("乙") && model.LabelDPlate1.Contains("己"))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "開" && model.LabelTPlate2.Contains("乙") && model.LabelDPlate2.Contains("己"))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "開" && model.LabelTPlate3.Contains("乙") && model.LabelDPlate3.Contains("己"))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "開" && model.LabelTPlate4.Contains("乙") && model.LabelDPlate4.Contains("己"))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "開" && model.LabelTPlate6.Contains("乙") && model.LabelDPlate6.Contains("己"))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "開" && model.LabelTPlate7.Contains("乙") && model.LabelDPlate7.Contains("己"))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "開" && model.LabelTPlate8.Contains("乙") && model.LabelDPlate8.Contains("己"))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "開" && model.LabelTPlate9.Contains("乙") && model.LabelDPlate9.Contains("己"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得人遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetRenDun(ref EightTextClass model)
        {
            string str = "人遁,";

            if (model.LabelEightDoor1 == "休" && model.LabelTPlate1.Contains("丁") && model.LabelEightGod1 == "太陰")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "休" && model.LabelTPlate2.Contains("丁") && model.LabelEightGod2 == "太陰")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "休" && model.LabelTPlate3.Contains("丁") && model.LabelEightGod3 == "太陰")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "休" && model.LabelTPlate4.Contains("丁") && model.LabelEightGod4 == "太陰")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "休" && model.LabelTPlate6.Contains("丁") && model.LabelEightGod6 == "太陰")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "休" && model.LabelTPlate7.Contains("丁") && model.LabelEightGod7 == "太陰")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "休" && model.LabelTPlate8.Contains("丁") && model.LabelEightGod8 == "太陰")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "休" && model.LabelTPlate9.Contains("丁") && model.LabelEightGod9 == "太陰")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得神遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetShenDun(ref EightTextClass model)
        {
            string str = "神遁,";

            if (model.LabelEightDoor1 == "生" && model.LabelTPlate1.Contains("丙") && model.LabelEightGod1 == "九天")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "生" && model.LabelTPlate2.Contains("丙") && model.LabelEightGod2 == "九天")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "生" && model.LabelTPlate3.Contains("丙") && model.LabelEightGod3 == "九天")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "生" && model.LabelTPlate4.Contains("丙") && model.LabelEightGod4 == "九天")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "生" && model.LabelTPlate6.Contains("丙") && model.LabelEightGod6 == "九天")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "生" && model.LabelTPlate7.Contains("丙") && model.LabelEightGod7 == "九天")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "生" && model.LabelTPlate8.Contains("丙") && model.LabelEightGod8 == "九天")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "生" && model.LabelTPlate9.Contains("丙") && model.LabelEightGod9 == "九天")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得鬼遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetGuiDun(ref EightTextClass model)
        {
            string str = "鬼遁,";

            if (model.LabelEightDoor1 == "杜" && model.LabelTPlate1.Contains("乙") && model.LabelEightGod1 == "九地")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "杜" && model.LabelTPlate2.Contains("乙") && model.LabelEightGod2 == "九地")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "杜" && model.LabelTPlate3.Contains("乙") && model.LabelEightGod3 == "九地")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "杜" && model.LabelTPlate4.Contains("乙") && model.LabelEightGod4 == "九地")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "杜" && model.LabelTPlate6.Contains("乙") && model.LabelEightGod6 == "九地")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "杜" && model.LabelTPlate7.Contains("乙") && model.LabelEightGod7 == "九地")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "杜" && model.LabelTPlate8.Contains("乙") && model.LabelEightGod8 == "九地")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "杜" && model.LabelTPlate9.Contains("乙") && model.LabelEightGod9 == "九地")
                model.LabelGMDKGoodGod9 += str;
            else if (model.LabelEightDoor1 == "休" && model.LabelTPlate1.Contains("丁") && model.LabelEightGod1 == "九地")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "休" && model.LabelTPlate2.Contains("丁") && model.LabelEightGod2 == "九地")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "休" && model.LabelTPlate3.Contains("丁") && model.LabelEightGod3 == "九地")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "休" && model.LabelTPlate4.Contains("丁") && model.LabelEightGod4 == "九地")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "休" && model.LabelTPlate6.Contains("丁") && model.LabelEightGod6 == "九地")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "休" && model.LabelTPlate7.Contains("丁") && model.LabelEightGod7 == "九地")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "休" && model.LabelTPlate8.Contains("丁") && model.LabelEightGod8 == "九地")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "休" && model.LabelTPlate9.Contains("丁") && model.LabelEightGod9 == "九地")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得風遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetFengDun(ref EightTextClass model)
        {
            string str = "風遁,";

            if ((model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休") && model.LabelTPlate4.Contains("乙"))
                model.LabelGMDKGoodGod4 += str;
        }

        /// <summary>
        /// 取得雲遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetYunDun(ref EightTextClass model)
        {
            string str = "雲遁,";

            if ((model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開" || model.LabelEightDoor1 == "休") && model.LabelTPlate1.Contains("乙") && model.LabelDPlate1.Contains("辛"))
                model.LabelGMDKGoodGod1 += str;
            else if ((model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開" || model.LabelEightDoor2 == "休") && model.LabelTPlate2.Contains("乙") && model.LabelDPlate2.Contains("辛"))
                model.LabelGMDKGoodGod2 += str;
            else if ((model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開" || model.LabelEightDoor3 == "休") && model.LabelTPlate3.Contains("乙") && model.LabelDPlate3.Contains("辛"))
                model.LabelGMDKGoodGod3 += str;
            else if ((model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休") && model.LabelTPlate4.Contains("乙") && model.LabelDPlate4.Contains("辛"))
                model.LabelGMDKGoodGod4 += str;
            else if ((model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開" || model.LabelEightDoor6 == "休") && model.LabelTPlate6.Contains("乙") && model.LabelDPlate6.Contains("辛"))
                model.LabelGMDKGoodGod6 += str;
            else if ((model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開" || model.LabelEightDoor7 == "休") && model.LabelTPlate7.Contains("乙") && model.LabelDPlate7.Contains("辛"))
                model.LabelGMDKGoodGod7 += str;
            else if ((model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開" || model.LabelEightDoor8 == "休") && model.LabelTPlate8.Contains("乙") && model.LabelDPlate8.Contains("辛"))
                model.LabelGMDKGoodGod8 += str;
            else if ((model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開" || model.LabelEightDoor9 == "休") && model.LabelTPlate9.Contains("乙") && model.LabelDPlate9.Contains("辛"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得龍遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetLongDun(ref EightTextClass model)
        {
            string str = "龍遁,";

            if (model.LabelEightDoor1 == "休" && model.LabelTPlate1.Contains("乙"))
                model.LabelGMDKGoodGod1 += str;
        }

        /// <summary>
        /// 取得虎遁
        /// </summary>
        /// <param name="model"></param>
        public static void GetHuDun(ref EightTextClass model)
        {
            string str = "虎遁,";

            if (model.LabelEightDoor8 == "休" && model.LabelTPlate8.Contains("乙") && (model.LabelDPlate8.Contains("庚") || model.LabelDPlate8.Contains("辛")))
                model.LabelGMDKGoodGod8 += str;
        }

        /// <summary>
        /// 取得三詐
        /// </summary>
        /// <param name="model"></param>
        public static void GetSanZha(ref EightTextClass model)
        {
            string str1 = "真詐,";
            string str2 = "重詐,";
            string str3 = "休詐,";

            if ((model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開" || model.LabelEightDoor1 == "休") && 
                (model.LabelTPlate1.Contains("乙") || model.LabelTPlate1.Contains("丙") || model.LabelTPlate1.Contains("丁") || 
                 model.LabelDPlate1.Contains("乙") || model.LabelDPlate1.Contains("丙") || model.LabelDPlate1.Contains("丁")))
            {
                if(model.LabelEightGod1 == "太陰")
                    model.LabelGMDKGoodGod1 += str1;
                else if(model.LabelEightGod1 == "九地")
                    model.LabelGMDKGoodGod1 += str2;
                else if(model.LabelEightGod1 == "六合")
                    model.LabelGMDKGoodGod1 += str3;
            }
            else if ((model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開" || model.LabelEightDoor2 == "休") &&
                (model.LabelTPlate2.Contains("乙") || model.LabelTPlate2.Contains("丙") || model.LabelTPlate2.Contains("丁") ||
                 model.LabelDPlate2.Contains("乙") || model.LabelDPlate2.Contains("丙") || model.LabelDPlate2.Contains("丁")))
            {
                if (model.LabelEightGod2 == "太陰")
                    model.LabelGMDKGoodGod2 += str1;
                else if (model.LabelEightGod2 == "九地")
                    model.LabelGMDKGoodGod2 += str2;
                else if (model.LabelEightGod2 == "六合")
                    model.LabelGMDKGoodGod2 += str3;
            }
            else if ((model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開" || model.LabelEightDoor3 == "休") &&
                (model.LabelTPlate3.Contains("乙") || model.LabelTPlate3.Contains("丙") || model.LabelTPlate3.Contains("丁") ||
                 model.LabelDPlate3.Contains("乙") || model.LabelDPlate3.Contains("丙") || model.LabelDPlate3.Contains("丁")))
            {
                if (model.LabelEightGod3 == "太陰")
                    model.LabelGMDKGoodGod3 += str1;
                else if (model.LabelEightGod3 == "九地")
                    model.LabelGMDKGoodGod3 += str2;
                else if (model.LabelEightGod3 == "六合")
                    model.LabelGMDKGoodGod3 += str3;
            }
            else if ((model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休") &&
                (model.LabelTPlate4.Contains("乙") || model.LabelTPlate4.Contains("丙") || model.LabelTPlate4.Contains("丁") ||
                 model.LabelDPlate4.Contains("乙") || model.LabelDPlate4.Contains("丙") || model.LabelDPlate4.Contains("丁")))
            {
                if (model.LabelEightGod4 == "太陰")
                    model.LabelGMDKGoodGod4 += str1;
                else if (model.LabelEightGod4 == "九地")
                    model.LabelGMDKGoodGod4 += str2;
                else if (model.LabelEightGod4 == "六合")
                    model.LabelGMDKGoodGod4 += str3;
            }
            else if ((model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開" || model.LabelEightDoor6 == "休") &&
                (model.LabelTPlate6.Contains("乙") || model.LabelTPlate6.Contains("丙") || model.LabelTPlate6.Contains("丁") ||
                 model.LabelDPlate6.Contains("乙") || model.LabelDPlate6.Contains("丙") || model.LabelDPlate6.Contains("丁")))
            {
                if (model.LabelEightGod6 == "太陰")
                    model.LabelGMDKGoodGod6 += str1;
                else if (model.LabelEightGod6 == "九地")
                    model.LabelGMDKGoodGod6 += str2;
                else if (model.LabelEightGod6 == "六合")
                    model.LabelGMDKGoodGod6 += str3;
            }
            else if ((model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開" || model.LabelEightDoor7 == "休") &&
                (model.LabelTPlate7.Contains("乙") || model.LabelTPlate7.Contains("丙") || model.LabelTPlate7.Contains("丁") ||
                 model.LabelDPlate7.Contains("乙") || model.LabelDPlate7.Contains("丙") || model.LabelDPlate7.Contains("丁")))
            {
                if (model.LabelEightGod7 == "太陰")
                    model.LabelGMDKGoodGod7 += str1;
                else if (model.LabelEightGod7 == "九地")
                    model.LabelGMDKGoodGod7 += str2;
                else if (model.LabelEightGod7 == "六合")
                    model.LabelGMDKGoodGod7 += str3;
            }
            else if ((model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開" || model.LabelEightDoor8 == "休") &&
                (model.LabelTPlate8.Contains("乙") || model.LabelTPlate8.Contains("丙") || model.LabelTPlate8.Contains("丁") ||
                 model.LabelDPlate8.Contains("乙") || model.LabelDPlate8.Contains("丙") || model.LabelDPlate8.Contains("丁")))
            {
                if (model.LabelEightGod8 == "太陰")
                    model.LabelGMDKGoodGod8 += str1;
                else if (model.LabelEightGod8 == "九地")
                    model.LabelGMDKGoodGod8 += str2;
                else if (model.LabelEightGod8 == "六合")
                    model.LabelGMDKGoodGod8 += str3;
            }
            else if ((model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開" || model.LabelEightDoor9 == "休") &&
                (model.LabelTPlate9.Contains("乙") || model.LabelTPlate9.Contains("丙") || model.LabelTPlate9.Contains("丁") ||
                 model.LabelDPlate9.Contains("乙") || model.LabelDPlate9.Contains("丙") || model.LabelDPlate9.Contains("丁")))
            {
                if (model.LabelEightGod9 == "太陰")
                    model.LabelGMDKGoodGod9 += str1;
                else if (model.LabelEightGod9 == "九地")
                    model.LabelGMDKGoodGod9 += str2;
                else if (model.LabelEightGod9 == "六合")
                    model.LabelGMDKGoodGod9 += str3;
            }
        }

        /// <summary>
        /// 取得地假
        /// </summary>
        /// <param name="model"></param>
        public static void GetDiJia(ref EightTextClass model)
        {
            string str = "地假,";

            if (model.LabelEightDoor1 == "杜" && (model.LabelTPlate1.Contains("丁") || model.LabelTPlate1.Contains("己") || model.LabelTPlate1.Contains("癸")) &&
                (model.LabelEightGod1 == "九地" || model.LabelEightGod1 == "太陰" || model.LabelEightGod1 == "六合"))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "杜" && (model.LabelTPlate2.Contains("丁") || model.LabelTPlate2.Contains("己") || model.LabelTPlate2.Contains("癸")) &&
                (model.LabelEightGod2 == "九地" || model.LabelEightGod2 == "太陰" || model.LabelEightGod2 == "六合"))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "杜" && (model.LabelTPlate3.Contains("丁") || model.LabelTPlate3.Contains("己") || model.LabelTPlate3.Contains("癸")) &&
                (model.LabelEightGod3 == "九地" || model.LabelEightGod3 == "太陰" || model.LabelEightGod3 == "六合"))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "杜" && (model.LabelTPlate4.Contains("丁") || model.LabelTPlate4.Contains("己") || model.LabelTPlate4.Contains("癸")) && 
                (model.LabelEightGod4 == "九地" || model.LabelEightGod4 == "太陰" || model.LabelEightGod4 == "六合"))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "杜" && (model.LabelTPlate6.Contains("丁") || model.LabelTPlate6.Contains("己") || model.LabelTPlate6.Contains("癸")) &&
                (model.LabelEightGod6 == "九地" || model.LabelEightGod6 == "太陰" || model.LabelEightGod6 == "六合"))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "杜" && (model.LabelTPlate7.Contains("丁") || model.LabelTPlate7.Contains("己") || model.LabelTPlate7.Contains("癸")) &&
                (model.LabelEightGod7 == "九地" || model.LabelEightGod7 == "太陰" || model.LabelEightGod7 == "六合"))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "杜" && (model.LabelTPlate8.Contains("丁") || model.LabelTPlate8.Contains("己") || model.LabelTPlate8.Contains("癸")) &&
                (model.LabelEightGod8 == "九地" || model.LabelEightGod8 == "太陰" || model.LabelEightGod8 == "六合"))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "杜" && (model.LabelTPlate9.Contains("丁") || model.LabelTPlate9.Contains("己") || model.LabelTPlate9.Contains("癸")) &&
                (model.LabelEightGod9 == "九地" || model.LabelEightGod9 == "太陰" || model.LabelEightGod9 == "六合"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得天假
        /// </summary>
        /// <param name="model"></param>
        public static void GetTianJia(ref EightTextClass model)
        {
            string str = "天假,";

            if (model.LabelEightDoor1 == "景" && (model.LabelTPlate1.Contains("乙") || model.LabelTPlate1.Contains("丙") || model.LabelTPlate1.Contains("丁")) &&
                model.LabelEightGod1 == "九天")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "景" && (model.LabelTPlate2.Contains("乙") || model.LabelTPlate2.Contains("丙") || model.LabelTPlate2.Contains("丁")) &&
                model.LabelEightGod2 == "九天")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "景" && (model.LabelTPlate3.Contains("乙") || model.LabelTPlate3.Contains("丙") || model.LabelTPlate3.Contains("丁")) &&
                model.LabelEightGod3 == "九天")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "景" && (model.LabelTPlate4.Contains("乙") || model.LabelTPlate4.Contains("丙") || model.LabelTPlate4.Contains("丁")) &&
                model.LabelEightGod4 == "九天")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "景" && (model.LabelTPlate6.Contains("乙") || model.LabelTPlate6.Contains("丙") || model.LabelTPlate6.Contains("丁")) &&
                model.LabelEightGod6 == "九天")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "景" && (model.LabelTPlate7.Contains("乙") || model.LabelTPlate7.Contains("丙") || model.LabelTPlate7.Contains("丁")) &&
                model.LabelEightGod7 == "九天")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "景" && (model.LabelTPlate8.Contains("乙") || model.LabelTPlate8.Contains("丙") || model.LabelTPlate8.Contains("丁")) &&
                model.LabelEightGod8 == "九天")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "景" && (model.LabelTPlate9.Contains("乙") || model.LabelTPlate9.Contains("丙") || model.LabelTPlate9.Contains("丁")) &&
                model.LabelEightGod9 == "九天")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得人假
        /// </summary>
        /// <param name="model"></param>
        public static void GetRenJia(ref EightTextClass model)
        {
            string str = "人假,";

            if (model.LabelEightDoor1 == "驚" && model.LabelTPlate1.Contains("壬") && model.LabelEightGod1 == "九天")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "驚" && model.LabelTPlate2.Contains("壬") && model.LabelEightGod2 == "九天")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "驚" && model.LabelTPlate3.Contains("壬") && model.LabelEightGod3 == "九天")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "驚" && model.LabelTPlate4.Contains("壬") && model.LabelEightGod4 == "九天")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "驚" && model.LabelTPlate6.Contains("壬") && model.LabelEightGod6 == "九天")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "驚" && model.LabelTPlate7.Contains("壬") && model.LabelEightGod7 == "九天")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "驚" && model.LabelTPlate8.Contains("壬") && model.LabelEightGod8 == "九天")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "驚" && model.LabelTPlate9.Contains("壬") && model.LabelEightGod9 == "九天")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得神假
        /// </summary>
        /// <param name="model"></param>
        public static void GetShenJia(ref EightTextClass model)
        {
            string str = "神假,";

            if (model.LabelEightDoor1 == "傷" && (model.LabelTPlate1.Contains("丁") || model.LabelTPlate1.Contains("己") || model.LabelTPlate1.Contains("癸")) &&
                model.LabelEightGod1 == "九地")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "傷" && (model.LabelTPlate2.Contains("丁") || model.LabelTPlate2.Contains("己") || model.LabelTPlate2.Contains("癸")) &&
                model.LabelEightGod2 == "九地")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "傷" && (model.LabelTPlate3.Contains("丁") || model.LabelTPlate3.Contains("己") || model.LabelTPlate3.Contains("癸")) &&
                model.LabelEightGod3 == "九地")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "傷" && (model.LabelTPlate4.Contains("丁") || model.LabelTPlate4.Contains("己") || model.LabelTPlate4.Contains("癸")) &&
                model.LabelEightGod4 == "九地")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "傷" && (model.LabelTPlate6.Contains("丁") || model.LabelTPlate6.Contains("己") || model.LabelTPlate6.Contains("癸")) &&
                model.LabelEightGod6 == "九地")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "傷" && (model.LabelTPlate7.Contains("丁") || model.LabelTPlate7.Contains("己") || model.LabelTPlate7.Contains("癸")) &&
                model.LabelEightGod7 == "九地")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "傷" && (model.LabelTPlate8.Contains("丁") || model.LabelTPlate8.Contains("己") || model.LabelTPlate8.Contains("癸")) &&
                model.LabelEightGod8 == "九地")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "傷" && (model.LabelTPlate9.Contains("丁") || model.LabelTPlate9.Contains("己") || model.LabelTPlate9.Contains("癸")) &&
                model.LabelEightGod9 == "九地")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得鬼假
        /// </summary>
        /// <param name="model"></param>
        public static void GetGuiJia(ref EightTextClass model)
        {
            string str = "鬼假,";

            if (model.LabelEightDoor1 == "死" && (model.LabelTPlate1.Contains("丁") || model.LabelTPlate1.Contains("己") || model.LabelTPlate1.Contains("癸")) &&
                model.LabelEightGod1 == "九地")
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == "死" && (model.LabelTPlate2.Contains("丁") || model.LabelTPlate2.Contains("己") || model.LabelTPlate2.Contains("癸")) &&
                model.LabelEightGod2 == "九地")
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == "死" && (model.LabelTPlate3.Contains("丁") || model.LabelTPlate3.Contains("己") || model.LabelTPlate3.Contains("癸")) &&
                model.LabelEightGod3 == "九地")
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == "死" && (model.LabelTPlate4.Contains("丁") || model.LabelTPlate4.Contains("己") || model.LabelTPlate4.Contains("癸")) &&
                model.LabelEightGod4 == "九地")
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == "死" && (model.LabelTPlate6.Contains("丁") || model.LabelTPlate6.Contains("己") || model.LabelTPlate6.Contains("癸")) &&
                model.LabelEightGod6 == "九地")
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == "死" && (model.LabelTPlate7.Contains("丁") || model.LabelTPlate7.Contains("己") || model.LabelTPlate7.Contains("癸")) &&
                model.LabelEightGod7 == "九地")
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == "死" && (model.LabelTPlate8.Contains("丁") || model.LabelTPlate8.Contains("己") || model.LabelTPlate8.Contains("癸")) &&
                model.LabelEightGod8 == "九地")
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == "死" && (model.LabelTPlate9.Contains("丁") || model.LabelTPlate9.Contains("己") || model.LabelTPlate9.Contains("癸")) &&
                model.LabelEightGod9 == "九地")
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得飛鳥跌穴
        /// </summary>
        /// <param name="model"></param>
        public static void GetFeiNiaoDieXue(ref EightTextClass model)
        {
            string str = "飛鳥跌穴,";

            if (model.LabelTPlate1.Contains("丙") && (model.LabelDPlate1.Contains(model.LabelFuFirst) || model.LabelDPlate1.Contains("戊")))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelTPlate2.Contains("丙") && (model.LabelDPlate2.Contains(model.LabelFuFirst) || model.LabelDPlate2.Contains("戊")))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelTPlate3.Contains("丙") && (model.LabelDPlate3.Contains(model.LabelFuFirst) || model.LabelDPlate3.Contains("戊")))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelTPlate4.Contains("丙") && (model.LabelDPlate4.Contains(model.LabelFuFirst) || model.LabelDPlate4.Contains("戊")))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelTPlate6.Contains("丙") && (model.LabelDPlate6.Contains(model.LabelFuFirst) || model.LabelDPlate6.Contains("戊")))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelTPlate7.Contains("丙") && (model.LabelDPlate7.Contains(model.LabelFuFirst) || model.LabelDPlate7.Contains("戊")))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelTPlate8.Contains("丙") && (model.LabelDPlate8.Contains(model.LabelFuFirst) || model.LabelDPlate8.Contains("戊")))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelTPlate9.Contains("丙") && (model.LabelDPlate9.Contains(model.LabelFuFirst) || model.LabelDPlate9.Contains("戊")))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 青龍返首
        /// </summary>
        /// <param name="model"></param>
        public static void GetQingLongFanShou(ref EightTextClass model)
        {
            string str = "青龍返首,";

            if ((model.LabelTPlate1.Contains(model.LabelFuFirst) || model.LabelTPlate1.Contains("戊")) && model.LabelDPlate1.Contains("丙"))
                model.LabelGMDKGoodGod1 += str;
            else if ((model.LabelTPlate2.Contains(model.LabelFuFirst) || model.LabelTPlate2.Contains("戊")) && model.LabelDPlate2.Contains("丙"))
                model.LabelGMDKGoodGod2 += str;
            else if ((model.LabelTPlate3.Contains(model.LabelFuFirst) || model.LabelTPlate3.Contains("戊")) && model.LabelDPlate3.Contains("丙"))
                model.LabelGMDKGoodGod3 += str;
            else if ((model.LabelTPlate4.Contains(model.LabelFuFirst) || model.LabelTPlate4.Contains("戊")) && model.LabelDPlate4.Contains("丙"))
                model.LabelGMDKGoodGod4 += str;
            else if ((model.LabelTPlate6.Contains(model.LabelFuFirst) || model.LabelTPlate6.Contains("戊")) && model.LabelDPlate6.Contains("丙"))
                model.LabelGMDKGoodGod6 += str;
            else if ((model.LabelTPlate7.Contains(model.LabelFuFirst) || model.LabelTPlate7.Contains("戊")) && model.LabelDPlate7.Contains("丙"))
                model.LabelGMDKGoodGod7 += str;
            else if ((model.LabelTPlate8.Contains(model.LabelFuFirst) || model.LabelTPlate8.Contains("戊")) && model.LabelDPlate8.Contains("丙"))
                model.LabelGMDKGoodGod8 += str;
            else if ((model.LabelDPlate9.Contains(model.LabelFuFirst) || model.LabelTPlate9.Contains("戊")) && model.LabelDPlate9.Contains("丙"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得玉女守門方
        /// </summary>
        /// <param name="model"></param>
        public static void GetYuNuShouMenFang(ref EightTextClass model)
        {
            string str = "玉女守門方,";
            string zhiShiStr = !string.IsNullOrEmpty(model.LabelZhiShi) ? model.LabelZhiShi.Substring(1, 1) : string.Empty;

            if (model.LabelEightDoor1 == zhiShiStr && model.LabelTPlate1.Contains("丁") && model.LabelDPlate1.Contains("丁"))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelEightDoor2 == zhiShiStr && model.LabelTPlate2.Contains("丁") && model.LabelDPlate2.Contains("丁"))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelEightDoor3 == zhiShiStr && model.LabelTPlate3.Contains("丁") && model.LabelDPlate3.Contains("丁"))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelEightDoor4 == zhiShiStr && model.LabelTPlate4.Contains("丁") && model.LabelDPlate4.Contains("丁"))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelEightDoor6 == zhiShiStr && model.LabelTPlate6.Contains("丁") && model.LabelDPlate6.Contains("丁"))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelEightDoor7 == zhiShiStr && model.LabelTPlate7.Contains("丁") && model.LabelDPlate7.Contains("丁"))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelEightDoor8 == zhiShiStr && model.LabelTPlate8.Contains("丁") && model.LabelDPlate8.Contains("丁"))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelEightDoor9 == zhiShiStr && model.LabelTPlate9.Contains("丁") && model.LabelDPlate9.Contains("丁"))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得權怡
        /// </summary>
        /// <param name="model"></param>
        public static void GetQuanYi(ref EightTextClass model)
        {
            string str = "權怡,";

            if ((model.LabelTPlate1.Contains("乙") || model.LabelTPlate1.Contains("丙") || model.LabelTPlate1.Contains("丁")) &&
                model.LabelDPlate1.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod1 += str;
            else if ((model.LabelTPlate2.Contains("乙") || model.LabelTPlate2.Contains("丙") || model.LabelTPlate2.Contains("丁")) &&
                model.LabelDPlate2.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod2 += str;
            else if ((model.LabelTPlate3.Contains("乙") || model.LabelTPlate3.Contains("丙") || model.LabelTPlate3.Contains("丁")) &&
                model.LabelDPlate3.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod3 += str;
            else if ((model.LabelTPlate4.Contains("乙") || model.LabelTPlate4.Contains("丙") || model.LabelTPlate4.Contains("丁")) &&
                model.LabelDPlate4.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod4 += str;
            else if ((model.LabelTPlate6.Contains("乙") || model.LabelTPlate6.Contains("丙") || model.LabelTPlate6.Contains("丁")) &&
                model.LabelDPlate6.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod6 += str;
            else if ((model.LabelTPlate7.Contains("乙") || model.LabelTPlate7.Contains("丙") || model.LabelTPlate7.Contains("丁")) &&
                model.LabelDPlate7.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod7 += str;
            else if ((model.LabelTPlate8.Contains("乙") || model.LabelTPlate8.Contains("丙") || model.LabelTPlate8.Contains("丁")) &&
                model.LabelDPlate8.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod8 += str;
            else if ((model.LabelTPlate9.Contains("乙") || model.LabelTPlate9.Contains("丙") || model.LabelTPlate9.Contains("丁")) &&
                model.LabelDPlate9.Contains(model.LabelFuFirst))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得相佐
        /// </summary>
        /// <param name="model"></param>
        public static void GetXiangZuo(ref EightTextClass model)
        {
            string str = "相佐,";

            if (model.LabelTPlate1.Contains(model.LabelFuFirst) && (model.LabelDPlate1.Contains("乙") || model.LabelDPlate1.Contains("丙") || model.LabelDPlate1.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor1))
                model.LabelGMDKGoodGod1 += str;
            else if (model.LabelTPlate2.Contains(model.LabelFuFirst) && (model.LabelDPlate2.Contains("乙") || model.LabelDPlate2.Contains("丙") || model.LabelDPlate2.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor2))
                model.LabelGMDKGoodGod2 += str;
            else if (model.LabelTPlate3.Contains(model.LabelFuFirst) && (model.LabelDPlate3.Contains("乙") || model.LabelDPlate3.Contains("丙") || model.LabelDPlate3.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor3))
                model.LabelGMDKGoodGod3 += str;
            else if (model.LabelTPlate4.Contains(model.LabelFuFirst) && (model.LabelDPlate4.Contains("乙") || model.LabelDPlate4.Contains("丙") || model.LabelDPlate4.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor4))
                model.LabelGMDKGoodGod4 += str;
            else if (model.LabelTPlate6.Contains(model.LabelFuFirst) && (model.LabelDPlate6.Contains("乙") || model.LabelDPlate6.Contains("丙") || model.LabelDPlate6.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor6))
                model.LabelGMDKGoodGod6 += str;
            else if (model.LabelTPlate7.Contains(model.LabelFuFirst) && (model.LabelDPlate7.Contains("乙") || model.LabelDPlate7.Contains("丙") || model.LabelDPlate7.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor7))
                model.LabelGMDKGoodGod7 += str;
            else if (model.LabelTPlate8.Contains(model.LabelFuFirst) && (model.LabelDPlate8.Contains("乙") || model.LabelDPlate8.Contains("丙") || model.LabelDPlate8.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor8))
                model.LabelGMDKGoodGod8 += str;
            else if (model.LabelTPlate9.Contains(model.LabelFuFirst) && (model.LabelDPlate9.Contains("乙") || model.LabelDPlate9.Contains("丙") || model.LabelDPlate9.Contains("丁")) &&
                model.LabelZhiFu.Contains(model.LabelEightDoor9))
                model.LabelGMDKGoodGod9 += str;
        }

        /// <summary>
        /// 取得地私門
        /// </summary>
        /// <param name="model"></param>
        public static void GetDiSiMen(ref EightTextClass model)
        {
            string str = "地私門,";

            if ((model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開" || model.LabelEightDoor1 == "休") &&
                (model.LabelTPlate1.Contains("乙") || model.LabelTPlate1.Contains("丙") || model.LabelTPlate1.Contains("丁") ||
                 model.LabelDPlate1.Contains("乙") || model.LabelDPlate1.Contains("丙") || model.LabelDPlate1.Contains("丁")))
                model.LabelGMDKGoodGod1 += str;
            else if ((model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開" || model.LabelEightDoor2 == "休") &&
                (model.LabelTPlate2.Contains("乙") || model.LabelTPlate2.Contains("丙") || model.LabelTPlate2.Contains("丁") ||
                 model.LabelDPlate2.Contains("乙") || model.LabelDPlate2.Contains("丙") || model.LabelDPlate2.Contains("丁")))
                model.LabelGMDKGoodGod2 += str;
            else if ((model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開" || model.LabelEightDoor3 == "休") &&
                (model.LabelTPlate3.Contains("乙") || model.LabelTPlate3.Contains("丙") || model.LabelTPlate3.Contains("丁") ||
                 model.LabelDPlate3.Contains("乙") || model.LabelDPlate3.Contains("丙") || model.LabelDPlate3.Contains("丁")))
                model.LabelGMDKGoodGod3 += str;
            else if ((model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休") &&
                (model.LabelTPlate4.Contains("乙") || model.LabelTPlate4.Contains("丙") || model.LabelTPlate4.Contains("丁") ||
                 model.LabelDPlate4.Contains("乙") || model.LabelDPlate4.Contains("丙") || model.LabelDPlate4.Contains("丁")))
                model.LabelGMDKGoodGod4 += str;
            else if ((model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開" || model.LabelEightDoor6 == "休") &&
                (model.LabelTPlate6.Contains("乙") || model.LabelTPlate6.Contains("丙") || model.LabelTPlate6.Contains("丁") ||
                 model.LabelDPlate6.Contains("乙") || model.LabelDPlate6.Contains("丙") || model.LabelDPlate6.Contains("丁")))
                model.LabelGMDKGoodGod6 += str;
            else if ((model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開" || model.LabelEightDoor7 == "休") &&
                (model.LabelTPlate7.Contains("乙") || model.LabelTPlate7.Contains("丙") || model.LabelTPlate7.Contains("丁") ||
                 model.LabelDPlate7.Contains("乙") || model.LabelDPlate7.Contains("丙") || model.LabelDPlate7.Contains("丁")))
                model.LabelGMDKGoodGod7 += str;
            else if ((model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開" || model.LabelEightDoor8 == "休") &&
                (model.LabelTPlate8.Contains("乙") || model.LabelTPlate8.Contains("丙") || model.LabelTPlate8.Contains("丁") ||
                 model.LabelDPlate8.Contains("乙") || model.LabelDPlate8.Contains("丙") || model.LabelDPlate8.Contains("丁")))
                model.LabelGMDKGoodGod8 += str;
            else if ((model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開" || model.LabelEightDoor9 == "休") &&
                (model.LabelTPlate9.Contains("乙") || model.LabelTPlate9.Contains("丙") || model.LabelTPlate9.Contains("丁") ||
                 model.LabelDPlate9.Contains("乙") || model.LabelDPlate9.Contains("丙") || model.LabelDPlate9.Contains("丁")))
                model.LabelGMDKGoodGod9 += str;
        }

        #endregion

        #region Get Bad God

        /// <summary>
        /// 取得青龍逃走
        /// </summary>
        /// <param name="model"></param>
        public static void GetQingLongTaoZou(ref EightTextClass model)
        {
            string str = "青龍逃走,";

            if (model.LabelTPlate1.Contains("乙") && model.LabelDPlate1.Contains("辛"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("乙") && model.LabelDPlate2.Contains("辛"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("乙") && model.LabelDPlate3.Contains("辛"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("乙") && model.LabelDPlate4.Contains("辛"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("乙") && model.LabelDPlate6.Contains("辛"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("乙") && model.LabelDPlate7.Contains("辛"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("乙") && model.LabelDPlate8.Contains("辛"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("乙") && model.LabelDPlate9.Contains("辛"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得白虎猖狂
        /// </summary>
        /// <param name="model"></param>
        public static void GetBaiHuChangKuang(ref EightTextClass model)
        {
            string str = "白虎猖狂,";

            if (model.LabelTPlate1.Contains("辛") && model.LabelDPlate1.Contains("乙"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("辛") && model.LabelDPlate2.Contains("乙"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("辛") && model.LabelDPlate3.Contains("乙"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("辛") && model.LabelDPlate4.Contains("乙"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("辛") && model.LabelDPlate6.Contains("乙"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("辛") && model.LabelDPlate7.Contains("乙"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("辛") && model.LabelDPlate8.Contains("乙"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("辛") && model.LabelDPlate9.Contains("乙"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得朱雀入江
        /// </summary>
        /// <param name="model"></param>
        public static void GetZhuQueRuJiang(ref EightTextClass model)
        {
            string str = "朱雀入江,";

            if (model.LabelTPlate1.Contains("丁") && model.LabelDPlate1.Contains("癸"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("丁") && model.LabelDPlate2.Contains("癸"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("丁") && model.LabelDPlate3.Contains("癸"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("丁") && model.LabelDPlate4.Contains("癸"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("丁") && model.LabelDPlate6.Contains("癸"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("丁") && model.LabelDPlate7.Contains("癸"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("丁") && model.LabelDPlate8.Contains("癸"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("丁") && model.LabelDPlate9.Contains("癸"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得騰蛇妖嬌
        /// </summary>
        /// <param name="model"></param>
        public static void GetTengSheYaoJiao(ref EightTextClass model)
        {
            string str = "騰蛇妖嬌,";

            if (model.LabelTPlate1.Contains("癸") && model.LabelDPlate1.Contains("丁"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("癸") && model.LabelDPlate2.Contains("丁"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("癸") && model.LabelDPlate3.Contains("丁"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("癸") && model.LabelDPlate4.Contains("丁"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("癸") && model.LabelDPlate6.Contains("丁"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("癸") && model.LabelDPlate7.Contains("丁"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("癸") && model.LabelDPlate8.Contains("丁"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("癸") && model.LabelDPlate9.Contains("丁"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得大格
        /// </summary>
        /// <param name="model"></param>
        public static void GetDaGe(ref EightTextClass model)
        {
            string str = "大格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("癸"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("癸"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("癸"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("癸"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("癸"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("癸"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("癸"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("癸"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得小格(伏格)
        /// </summary>
        /// <param name="model"></param>
        public static void GetXiaoGe(ref EightTextClass model)
        {
            string str = "小格(伏格),";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("壬"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("壬"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("壬"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("壬"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("壬"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("壬"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("壬"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("壬"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得刑格
        /// </summary>
        /// <param name="model"></param>
        public static void GetXingGe(ref EightTextClass model)
        {
            string str = "刑格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("己"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("己"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("己"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("己"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("己"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("己"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("己"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("己"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得歲格
        /// </summary>
        /// <param name="model"></param>
        public static void GetYearGe(ref EightTextClass model)
        {
            string str = "歲格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelE1))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelE1))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelE1))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelE1))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelE1))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelE1))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelE1))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelE1))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得月朔格
        /// </summary>
        /// <param name="model"></param>
        public static void GetMonthGe(ref EightTextClass model)
        {
            string str = "月朔格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelE3))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelE3))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelE3))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelE3))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelE3))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelE3))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelE3))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelE3))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得日格
        /// </summary>
        /// <param name="model"></param>
        public static void GetDayGe(ref EightTextClass model)
        {
            string str = "日格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelE5))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelE5))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelE5))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelE5))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelE5))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelE5))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelE5))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelE5))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得時格(伏吟格)
        /// </summary>
        /// <param name="model"></param>
        public static void GetTimeGe(ref EightTextClass model)
        {
            string str = "時格(伏吟格),";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelE7))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelE7))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelE7))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelE7))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelE7))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelE7))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelE7))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelE7))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得勃
        /// </summary>
        /// <param name="model"></param>
        public static void GetBo(ref EightTextClass model)
        {
            string str = "勃,";

            if (model.LabelTPlate1.Contains("丙") && model.LabelDPlate1.Contains("庚"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("丙") && model.LabelDPlate2.Contains("庚"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("丙") && model.LabelDPlate3.Contains("庚"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("丙") && model.LabelDPlate4.Contains("庚"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("丙") && model.LabelDPlate6.Contains("庚"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("丙") && model.LabelDPlate7.Contains("庚"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("丙") && model.LabelDPlate8.Contains("庚"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("丙") && model.LabelDPlate9.Contains("庚"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得格
        /// </summary>
        /// <param name="model"></param>
        public static void GetGe(ref EightTextClass model)
        {
            string str = "格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("癸"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("癸"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("癸"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("癸"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("癸"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("癸"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("癸"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("癸"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得熒入白
        /// </summary>
        /// <param name="model"></param>
        public static void GetYingRuBai(ref EightTextClass model)
        {
            string str = "熒入白,";

            if (model.LabelTPlate1.Contains("丙") && model.LabelDPlate1.Contains("庚"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("丙") && model.LabelDPlate2.Contains("庚"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("丙") && model.LabelDPlate3.Contains("庚"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("丙") && model.LabelDPlate4.Contains("庚"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("丙") && model.LabelDPlate6.Contains("庚"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("丙") && model.LabelDPlate7.Contains("庚"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("丙") && model.LabelDPlate8.Contains("庚"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("丙") && model.LabelDPlate9.Contains("庚"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得白入熒
        /// </summary>
        /// <param name="model"></param>
        public static void GetBaiRuYing(ref EightTextClass model)
        {
            string str = "白入熒,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("丙"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("丙"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("丙"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("丙"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("丙"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("丙"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("丙"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("丙"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得伏干格
        /// </summary>
        /// <param name="model"></param>
        public static void GetFuGanGe(ref EightTextClass model)
        {
            string str = "伏干格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelE5))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelE5))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelE5))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelE5))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelE5))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelE5))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelE5))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelE5))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得飛干格
        /// </summary>
        /// <param name="model"></param>
        public static void GetFeiGanGe(ref EightTextClass model)
        {
            string str = "飛干格,";

            if (model.LabelTPlate1.Contains(model.LabelE5) && model.LabelDPlate1.Contains("庚"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains(model.LabelE5) && model.LabelDPlate2.Contains("庚"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains(model.LabelE5) && model.LabelDPlate3.Contains("庚"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains(model.LabelE5) && model.LabelDPlate4.Contains("庚"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains(model.LabelE5) && model.LabelDPlate6.Contains("庚"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains(model.LabelE5) && model.LabelDPlate7.Contains("庚"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains(model.LabelE5) && model.LabelDPlate8.Contains("庚"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains(model.LabelE5) && model.LabelDPlate9.Contains("庚"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得伏宮格
        /// </summary>
        /// <param name="model"></param>
        public static void GetFuGongGe(ref EightTextClass model)
        {
            string str = "伏宮格,";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains(model.LabelFuFirst))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得飛宮格
        /// </summary>
        /// <param name="model"></param>
        public static void GetFeiGongGe(ref EightTextClass model)
        {
            string str = "飛宮格,";

            if (model.LabelTPlate1.Contains(model.LabelFuFirst) && model.LabelDPlate1.Contains("庚"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains(model.LabelFuFirst) && model.LabelDPlate2.Contains("庚"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains(model.LabelFuFirst) && model.LabelDPlate3.Contains("庚"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains(model.LabelFuFirst) && model.LabelDPlate4.Contains("庚"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains(model.LabelFuFirst) && model.LabelDPlate6.Contains("庚"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains(model.LabelFuFirst) && model.LabelDPlate7.Contains("庚"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains(model.LabelFuFirst) && model.LabelDPlate8.Contains("庚"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains(model.LabelFuFirst) && model.LabelDPlate9.Contains("庚"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得戰格(同宮格)
        /// </summary>
        /// <param name="model"></param>
        public static void GetZhanGe(ref EightTextClass model)
        {
            string str = "戰格(同宮格),";

            if (model.LabelTPlate1.Contains("庚") && model.LabelDPlate1.Contains("庚"))
                model.LabelGMDKBadGod1 += str;
            else if (model.LabelTPlate2.Contains("庚") && model.LabelDPlate2.Contains("庚"))
                model.LabelGMDKBadGod2 += str;
            else if (model.LabelTPlate3.Contains("庚") && model.LabelDPlate3.Contains("庚"))
                model.LabelGMDKBadGod3 += str;
            else if (model.LabelTPlate4.Contains("庚") && model.LabelDPlate4.Contains("庚"))
                model.LabelGMDKBadGod4 += str;
            else if (model.LabelTPlate6.Contains("庚") && model.LabelDPlate6.Contains("庚"))
                model.LabelGMDKBadGod6 += str;
            else if (model.LabelTPlate7.Contains("庚") && model.LabelDPlate7.Contains("庚"))
                model.LabelGMDKBadGod7 += str;
            else if (model.LabelTPlate8.Contains("庚") && model.LabelDPlate8.Contains("庚"))
                model.LabelGMDKBadGod8 += str;
            else if (model.LabelTPlate9.Contains("庚") && model.LabelDPlate9.Contains("庚"))
                model.LabelGMDKBadGod9 += str;
        }

        /// <summary>
        /// 取得八門伏吟
        /// </summary>
        /// <param name="model"></param>
        public static void GetEightDoorFuYin(ref EightTextClass model)
        {
            string str = "八門伏吟,";

            if (model.LabelEightDoor1 == "休" && model.LabelEightDoor8 == "生" && model.LabelEightDoor3 == "傷" && model.LabelEightDoor4 == "杜" ||
                model.LabelEightDoor9 == "景" && model.LabelEightDoor2 == "死" && model.LabelEightDoor7 == "驚" && model.LabelEightDoor6 == "開")
                model.LabelGMDKBadGodOther = str;
        }

        // <summary>
        /// 取得九星伏吟
        /// </summary>
        /// <param name="model"></param>
        public static void GetNineStarFuYin(ref EightTextClass model)
        {
            string str = "九星伏吟,";

            if (model.LabelNineStar1 == "蓬" && model.LabelNineStar8 == "任" && model.LabelNineStar3 == "沖" && model.LabelNineStar4 == "輔" &&
                model.LabelNineStar9 == "英" && model.LabelNineStar2 == "芮" && model.LabelNineStar7 == "柱" && model.LabelNineStar6 == "心")
                model.LabelGMDKBadGodOther = str;
        }

        /// <summary>
        /// 取得六儀伏吟
        /// </summary>
        /// <param name="model"></param>
        public static void GetSixYiFuYin(ref EightTextClass model)
        {
            string str = "六儀伏吟,";

            if (model.LabelDPlate1.Contains("戊") && model.LabelDPlate8.Contains("丙") && model.LabelDPlate3.Contains("庚") && model.LabelDPlate4.Contains("辛") && model.LabelDPlate5.Contains("壬") &&
                model.LabelDPlate9.Contains("乙") && model.LabelDPlate2.Contains("己") && model.LabelDPlate7.Contains("丁") && model.LabelDPlate6.Contains("癸"))
                model.LabelGMDKBadGodOther = str;
            else if (model.LabelTPlate1.Contains("戊") && model.LabelTPlate8.Contains("丙") && model.LabelTPlate3.Contains("庚") && model.LabelTPlate4.Contains("辛") &&
                model.LabelTPlate9.Contains("乙") && model.LabelTPlate2.Contains("己壬") && model.LabelTPlate7.Contains("丁") && model.LabelTPlate6.Contains("癸"))
                model.LabelGMDKBadGodOther = str;
        }

        /// <summary>
        /// 取得十天干伏吟
        /// </summary>
        /// <param name="model"></param>
        public static void GetTenTanGaNFuYin(ref EightTextClass model)
        {
            string str = "十天干伏吟,";

            if ((model.LabelDPlate1.Contains("戊") && model.LabelDPlate8.Contains("丙") && model.LabelDPlate3.Contains("庚") && model.LabelDPlate4.Contains("辛") && model.LabelDPlate5.Contains("壬") &&
                model.LabelDPlate9.Contains("乙") && model.LabelDPlate2.Contains("己") && model.LabelDPlate7.Contains("丁") && model.LabelDPlate6.Contains("癸")) && 
            (model.LabelTPlate1.Contains("戊") && model.LabelTPlate8.Contains("丙") && model.LabelTPlate3.Contains("庚") && model.LabelTPlate4.Contains("辛") &&
                model.LabelTPlate9.Contains("乙") && model.LabelTPlate2.Contains("己壬") && model.LabelTPlate7.Contains("丁") && model.LabelTPlate6.Contains("癸")))
                model.LabelGMDKBadGodOther = str;
        }

        #endregion

        #region Get Position

        /// <summary>
        /// 取得基本吉方位
        /// </summary>
        /// <param name="model"></param>
        public static void GetDefaultGood(ref EightTextClass model)
        {
            if (model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開" || model.LabelEightDoor1 == "休")
            {
                model.LabelGoodPosition += "1,";
                model.LabelGoodPositionText += GetPositionText(1) + ",";
            }
            if (model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開" || model.LabelEightDoor2 == "休")
            {
                model.LabelGoodPosition += "2,";
                model.LabelGoodPositionText += GetPositionText(2) + ",";
            }
            if (model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開" || model.LabelEightDoor3 == "休")
            {
                model.LabelGoodPosition += "3,";
                model.LabelGoodPositionText += GetPositionText(3) + ",";
            }
            if (model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休")
            {
                model.LabelGoodPosition += "4,";
                model.LabelGoodPositionText += GetPositionText(4) + ",";
            }
            if (model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開" || model.LabelEightDoor6 == "休")
            {
                model.LabelGoodPosition += "6,";
                model.LabelGoodPositionText += GetPositionText(6) + ",";
            }
            if (model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開" || model.LabelEightDoor7 == "休")
            {
                model.LabelGoodPosition += "7,";
                model.LabelGoodPositionText += GetPositionText(7) + ",";
            }
            if (model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開" || model.LabelEightDoor8 == "休")
            {
                model.LabelGoodPosition += "8,";
                model.LabelGoodPositionText += GetPositionText(8) + ",";
            }
            if (model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開" || model.LabelEightDoor9 == "休")
            {
                model.LabelGoodPosition += "9,";
                model.LabelGoodPositionText += GetPositionText(9) + ",";
            }

            if (!string.IsNullOrEmpty(model.LabelGoodPosition))
                model.LabelGoodPosition = model.LabelGoodPosition.Substring(0, model.LabelGoodPosition.Length - 1);

            if (!string.IsNullOrEmpty(model.LabelGoodPositionText))
                model.LabelGoodPositionText = model.LabelGoodPositionText.Substring(0, model.LabelGoodPositionText.Length - 1);
        }

        /// <summary>
        /// 取得考試/廣告/搬家吉方位
        /// </summary>
        /// <param name="model"></param>
        public static void GetPosition2(ref EightTextClass model)
        {
            if (model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開" || model.LabelEightDoor1 == "休" || model.LabelEightDoor1 == "景")
            {
                model.LabelGoodPosition += "1,";
                model.LabelGoodPositionText += GetPositionText(1) + ",";
            }
            if (model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開" || model.LabelEightDoor2 == "休" || model.LabelEightDoor2 == "景")
            {
                model.LabelGoodPosition += "2,";
                model.LabelGoodPositionText += GetPositionText(2) + ",";
            }
            if (model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開" || model.LabelEightDoor3 == "休" || model.LabelEightDoor3 == "景")
            {
                model.LabelGoodPosition += "3,";
                model.LabelGoodPositionText += GetPositionText(3) + ",";
            }
            if (model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開" || model.LabelEightDoor4 == "休" || model.LabelEightDoor4 == "景")
            {
                model.LabelGoodPosition += "4,";
                model.LabelGoodPositionText += GetPositionText(4) + ",";
            }
            if (model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開" || model.LabelEightDoor6 == "休" || model.LabelEightDoor6 == "景")
            {
                model.LabelGoodPosition += "6,";
                model.LabelGoodPositionText += GetPositionText(6) + ",";
            }
            if (model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開" || model.LabelEightDoor7 == "休" || model.LabelEightDoor7 == "景")
            {
                model.LabelGoodPosition += "7,";
                model.LabelGoodPositionText += GetPositionText(7) + ",";
            }
            if (model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開" || model.LabelEightDoor8 == "休" || model.LabelEightDoor8 == "景")
            {
                model.LabelGoodPosition += "8,";
                model.LabelGoodPositionText += GetPositionText(8) + ",";
            }
            if (model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開" || model.LabelEightDoor9 == "休" || model.LabelEightDoor9 == "景")
            {
                model.LabelGoodPosition += "9,";
                model.LabelGoodPositionText += GetPositionText(9) + ",";
            }

            if (!string.IsNullOrEmpty(model.LabelGoodPosition))
                model.LabelGoodPosition = model.LabelGoodPosition.Substring(0, model.LabelGoodPosition.Length - 1);

            if (!string.IsNullOrEmpty(model.LabelGoodPositionText))
                model.LabelGoodPositionText = model.LabelGoodPositionText.Substring(0, model.LabelGoodPositionText.Length - 1);
        }

        /// <summary>
        /// 取得隱密吉方位
        /// </summary>
        /// <param name="model"></param>
        public static void GetPosition3(ref EightTextClass model)
        {
            if (model.LabelEightDoor1 == "杜")
            {
                model.LabelGoodPosition += "1,";
                model.LabelGoodPositionText += GetPositionText(1) + ",";
            }
            if (model.LabelEightDoor2 == "杜")
            {
                model.LabelGoodPosition += "2,";
                model.LabelGoodPositionText += GetPositionText(2) + ",";
            }
            if (model.LabelEightDoor3 == "杜")
            {
                model.LabelGoodPosition += "3,";
                model.LabelGoodPositionText += GetPositionText(3) + ",";
            }
            if (model.LabelEightDoor4 == "杜")
            {
                model.LabelGoodPosition += "4,";
                model.LabelGoodPositionText += GetPositionText(4) + ",";
            }
            if (model.LabelEightDoor6 == "杜")
            {
                model.LabelGoodPosition += "6,";
                model.LabelGoodPositionText += GetPositionText(6) + ",";
            }
            if (model.LabelEightDoor7 == "杜")
            {
                model.LabelGoodPosition += "7,";
                model.LabelGoodPositionText += GetPositionText(7) + ",";
            }
            if (model.LabelEightDoor8 == "杜")
            {
                model.LabelGoodPosition += "8,";
                model.LabelGoodPositionText += GetPositionText(8) + ",";
            }
            if (model.LabelEightDoor9 == "杜")
            {
                model.LabelGoodPosition += "9,";
                model.LabelGoodPositionText += GetPositionText(9) + ",";
            }

            if (!string.IsNullOrEmpty(model.LabelGoodPosition))
                model.LabelGoodPosition = model.LabelGoodPosition.Substring(0, model.LabelGoodPosition.Length - 1);

            if (!string.IsNullOrEmpty(model.LabelGoodPositionText))
                model.LabelGoodPositionText = model.LabelGoodPositionText.Substring(0, model.LabelGoodPositionText.Length - 1);
        }

        /// <summary>
        /// 取得博戲吉方位
        /// </summary>
        /// <param name="model"></param>
        public static void GetPosition4(ref EightTextClass model)
        {
            if (model.LabelEightDoor1 == "傷")
            {
                model.LabelGoodPosition += "1,";
                model.LabelGoodPositionText += GetPositionText(1) + ",";
            }
            if (model.LabelEightDoor2 == "傷")
            {
                model.LabelGoodPosition += "2,";
                model.LabelGoodPositionText += GetPositionText(2) + ",";
            }
            if (model.LabelEightDoor3 == "傷")
            {
                model.LabelGoodPosition += "3,";
                model.LabelGoodPositionText += GetPositionText(3) + ",";
            }
            if (model.LabelEightDoor4 == "傷")
            {
                model.LabelGoodPosition += "4,";
                model.LabelGoodPositionText += GetPositionText(4) + ",";
            }
            if (model.LabelEightDoor6 == "傷")
            {
                model.LabelGoodPosition += "6,";
                model.LabelGoodPositionText += GetPositionText(6) + ",";
            }
            if (model.LabelEightDoor7 == "傷")
            {
                model.LabelGoodPosition += "7,";
                model.LabelGoodPositionText += GetPositionText(7) + ",";
            }
            if (model.LabelEightDoor8 == "傷")
            {
                model.LabelGoodPosition += "8,";
                model.LabelGoodPositionText += GetPositionText(8) + ",";
            }
            if (model.LabelEightDoor9 == "傷")
            {
                model.LabelGoodPosition += "9,";
                model.LabelGoodPositionText += GetPositionText(9) + ",";
            }

            if (!string.IsNullOrEmpty(model.LabelGoodPosition))
                model.LabelGoodPosition = model.LabelGoodPosition.Substring(0, model.LabelGoodPosition.Length - 1);

            if (!string.IsNullOrEmpty(model.LabelGoodPositionText))
                model.LabelGoodPositionText = model.LabelGoodPositionText.Substring(0, model.LabelGoodPositionText.Length - 1);
        }

        /// <summary>
        /// 取得談判吉方位
        /// </summary>
        /// <param name="model"></param>
        public static void GetPosition5(ref EightTextClass model)
        {
            if (model.LabelEightDoor1 == "生" || model.LabelEightDoor1 == "開")
            {
                model.LabelGoodPosition += "1,";
                model.LabelGoodPositionText += GetPositionText(1) + ",";
            }
            if (model.LabelEightDoor2 == "生" || model.LabelEightDoor2 == "開")
            {
                model.LabelGoodPosition += "2,";
                model.LabelGoodPositionText += GetPositionText(2) + ",";
            }
            if (model.LabelEightDoor3 == "生" || model.LabelEightDoor3 == "開")
            {
                model.LabelGoodPosition += "3,";
                model.LabelGoodPositionText += GetPositionText(3) + ",";
            }
            if (model.LabelEightDoor4 == "生" || model.LabelEightDoor4 == "開")
            {
                model.LabelGoodPosition += "4,";
                model.LabelGoodPositionText += GetPositionText(4) + ",";
            }
            if (model.LabelEightDoor6 == "生" || model.LabelEightDoor6 == "開")
            {
                model.LabelGoodPosition += "6,";
                model.LabelGoodPositionText += GetPositionText(6) + ",";
            }
            if (model.LabelEightDoor7 == "生" || model.LabelEightDoor7 == "開")
            {
                model.LabelGoodPosition += "7,";
                model.LabelGoodPositionText += GetPositionText(7) + ",";
            }
            if (model.LabelEightDoor8 == "生" || model.LabelEightDoor8 == "開")
            {
                model.LabelGoodPosition += "8,";
                model.LabelGoodPositionText += GetPositionText(8) + ",";
            }
            if (model.LabelEightDoor9 == "生" || model.LabelEightDoor9 == "開")
            {
                model.LabelGoodPosition += "9,";
                model.LabelGoodPositionText += GetPositionText(9) + ",";
            }

            if (!string.IsNullOrEmpty(model.LabelGoodPosition))
                model.LabelGoodPosition = model.LabelGoodPosition.Substring(0, model.LabelGoodPosition.Length - 1);

            if (!string.IsNullOrEmpty(model.LabelGoodPositionText))
                model.LabelGoodPositionText = model.LabelGoodPositionText.Substring(0, model.LabelGoodPositionText.Length - 1);
        }

        /// <summary>
        /// 取得所求備註
        /// </summary>
        /// <param name="model"></param>
        public static void GetAskRemark(ref EightTextClass model)
        {
            switch(model.ddlAsk)
            {
                case "2":
                    model.LabelAskRemark = @"何時求醫須運用其門遁假如下:<br/>
                                            1.四處尋醫而找不到病因時。<br/>
                                            2.難醫之疾病時，需要醫師慎重診斷醫治時。<br/>
                                            3.重大病症之醫治、治療、手術等，須以初次診斷為要。<br/>
                                            4.母親生產是以初次到醫院作產檢為要，此時可運用奇門遁甲，以後則按醫師指示行是即可。<br/>
                                            <br/>生門:與生命搏鬥之重症最宜。<br/>
                                            開門:開刀、手術、醫療等。<br/>
                                            休門:治療麻煩雜症時。";
                    break;
                case "3":
                    model.LabelAskRemark = @"景門:奏書、稟文可用。";
                    break;
                case "4":
                    model.LabelAskRemark = @"景門為主，次為生開休三吉門。";
                    break;
                case "9":
                    model.LabelAskRemark = @"以休門為主，次為生、開、景三門。";
                    break;
                case "10":
                    model.LabelAskRemark = @"以生門為主，次為開門。";
                    break;
                case "11":
                    model.LabelAskRemark = @"以休門僅限於娛樂性競賽。";
                    break;
                default:
                    model.LabelAskRemark = "無";
                    break;
            }
        }
        
        /// <summary>
        /// 取得方位
        /// </summary>
        /// <param name="num">宮位數</param>
        /// <returns></returns>
        public static string GetPositionText(int num)
        {
            string result = string.Empty;

            switch(num)
            {
                case 1:
                    result = "北方";
                    break;
                case 2:
                    result = "西南方";
                    break;
                case 3:
                    result = "東方";
                    break;
                case 4:
                    result = "東南方";
                    break;
                case 6:
                    result = "西北方";
                    break;
                case 7:
                    result = "西方";
                    break;
                case 8:
                    result = "東北方";
                    break;
                case 9:
                    result = "南方";
                    break;
            }

            return result;
        }

        #endregion
    }
}