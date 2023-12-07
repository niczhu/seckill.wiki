BaseAction中封装了jsp与action交互用到的预处理数据 
com.ucap.common.action.BaseAction#prepareParam
- menueId
- opList
- forSel
- 分页pageNum , start ,limit

Action类中封装的属性需要有get/set，自动传入jsp中；

后台入口：
index.jsp
MainAction
HomeIndexAction


准备列表查询的where参数<br/>
     * request传入参数名命名可使用前缀规则:<br/>
     * 相等(String)：eqString_<br/>
     * 相等(int)：eqInt_<br/>
     * 相等(long)：eqLong_<br/>
     * 不相等(String)：notEqString_<br/>
     * 不相等(int)：notEqInt_<br/>
     * 不相等(long)：notEqLong_<br/>
     * 空：isNull_<br/>
     * 非空：isNotNull_<br/>
     * 左模糊：likeEN_<br/>
     * 右模糊：likeST_<br/>
     * 全模糊：likeALL_<br/>
     * 小于：ltString_<br/>
     * 大于：gtString_<br/>
     * 日期小于等于：eltTimestamp_<br/>
     * 日期大于等于：egtTimestampCurr_<br/>