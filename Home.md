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
            switch (model.mode)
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

            switch (model.mode)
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
            else if (tdStr == model.LabelDPlate2.Substring(0, 1))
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
            else if (model.LabelFuFirst == model.LabelDPlate2.Substring(0, 1))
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

            switch (model.mode)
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
                model.LabelZhiShih = "一休";
                tRadomStr = "1,8,3,4,9,2,7,6";
                firstRun = "1";
            }
            else if (model.LabelFuFirst == model.LabelDPlate2.Substring(0, 1))
            {
                model.LabelZhiShih = "二死";
                tRadomStr = "2,7,6,1,8,3,4,9";
                firstRun = "2";
            }
            else if (model.LabelFuFirst == model.LabelDPlate3)
            {
                model.LabelZhiShih = "三傷";
                tRadomStr = "3,4,9,2,7,6,1,8";
                firstRun = "3";
            }
            else if (model.LabelFuFirst == model.LabelDPlate4)
            {
                model.LabelZhiShih = "四杜";
                tRadomStr = "4,9,2,7,6,1,8,3";
                firstRun = "4";
            }
            else if (model.LabelFuFirst == model.LabelDPlate5)
            {
                model.LabelZhiShih = "五死";
                tRadomStr = "2,7,6,1,8,3,4,9";
                firstRun = "5";
            }
            else if (model.LabelFuFirst == model.LabelDPlate6)
            {
                model.LabelZhiShih = "六開";
                tRadomStr = "6,1,8,3,4,9,2,7";
                firstRun = "6";
            }
            else if (model.LabelFuFirst == model.LabelDPlate7)
            {
                model.LabelZhiShih = "七驚";
                tRadomStr = "7,6,1,8,3,4,9,2";
                firstRun = "7";
            }
            else if (model.LabelFuFirst == model.LabelDPlate8)
            {
                model.LabelZhiShih = "八生";
                tRadomStr = "8,3,4,9,2,7,6,1";
                firstRun = "8";
            }
            else if (model.LabelFuFirst == model.LabelDPlate9)
            {
                model.LabelZhiShih = "九景";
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

            switch (model.mode)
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
                    result = "符";
                    break;
                case 2:
                    result = "蛇";
                    break;
                case 3:
                    result = "陰";
                    break;
                case 4:
                    result = "合";
                    break;
                case 5:
                    result = "陳";
                    break;
                case 6:
                    result = "雀";
                    break;
                case 7:
                    result = "地";
                    break;
                case 8:
                    result = "天";
                    break;
            }

            return result;
        }

        #endregion
    }
}
