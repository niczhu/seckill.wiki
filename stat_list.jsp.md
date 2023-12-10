```java

<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="tags" tagdir="/WEB-INF/tags" %>
<html>
<head>
    <title>${DESC_MODEL}</title>
    <%@ include file="/WEB-INF/jsp/common/layui_head.jsp" %>
</head>
<body>
<div class="layui-main-area">

    <div class="layui-row" style="margin-bottom: 6px;margin-top: 5px;">
        <div class="layui-col-md6">
            <div class="layui-card">
                <div id="sitPv" class="layui-card-header" style="font-size: 24px; text-align: center;">0</div>
                <div  class="layui-card-body" style="text-align: center;">平台浏览总人数</div>
            </div>
        </div>
        <div class="layui-col-md6">
            <div class="layui-card" >
                <div id="policyPv" class="layui-card-header" style="font-size: 24px; text-align: center;">0</div>
                <div class="layui-card-body" style="text-align: center;">政策浏览总人数</div>
            </div>
        </div>
    </div>

    <form class="layui-form" action="">
        <input type="hidden" id="menuId" name="menuId" value="${menuId}">
        <input type="hidden" name="ui" value="layui">

        <%--搜索框--%>
        <div class="search m-search-box">
            <div class="layui-form-item" style="margin-top: 20px;">
                <div class="layui-inline">
                    <label class="layui-form-label"> 筛选时间 </label>
                    <div class="layui-input-inline" style="width: 100px;">
                        <input type="text" name="startTime" id="startTime" lay-verify="startTime" autocomplete="off"
                               class="layui-input">
                    </div>
                    <div class="layui-form-mid"> 至</div>
                    <div class="layui-input-inline" style="width: 100px;">
                        <input type="text" name="endTime" id="endTime" lay-verify="endTime" autocomplete="off"
                               class="layui-input">
                    </div>
                </div>
                <!-- 按钮 -->
                <div class="layui-inline m-search-btn">
                    <button class="layui-btn my-btn-red" lay-submit lay-filter="search" id="search">搜索</button>
                    <button class="layui-btn my-btn-gray" id="clear">清除</button>
                </div>
            </div>
        </div>

        <div class="m-card-table" style="margin-left: 3px;margin-right: 3px;">
            <!-- 列表 -->
            <table class="layui-table" lay-skin="line" id="list" lay-filter="list"></table>
        </div>
    </form>

    <%--搜索框end--%>
</div>
</body>

<%--按钮权限--%>
<script type="text/javascript">
    var right = [];
    <c:forEach items="${opList}" var="item">
    right.push('${item}');
    </c:forEach>

    function contain(privilege) {
        var contain = false;
        right.forEach(function (item) {
            if (item == privilege) {
                contain = true;
            }
        });
        return contain;
    }

    var menuId = '${menuId}';
    var modelCode = '${modelCode}';

    layui.use(['jquery', 'layer'], function () {
        var $ = layui.jquery;
        var layer = layui.layer;
        // 发起Ajax请求获取数据
        $.ajax({
            url: '${ctx}/${MODEL_CODE}/jycyStat!dashboardJson.action',
            type: 'GET',
            dataType: 'json',
            success: function (dashboardData) {
                // 将返回的数据渲染到页面上
                $('#sitPv').text('sitPv: ' + dashboardData.sitPv);
                $('#policyPv').text('policyPv: ' + dashboardData.policyPv);
            },
            error: function (xhr, status, error) {
                // 请求失败时处理错误
                layer.msg('请求失败：' + error);
            }
        });
    });
</script>

<%--列表js--%>
<script type="text/javascript" src="${ctx}/resource/js/jycypolicy/stat_list.js?v=1"></script>

<%--操作列--%>
<script type="text/html" id="op">
    <%--    <a class="layui-btn layui-btn-sm myLayui-btn-operate" title="查看"--%>
    <%--       href="${modelCode}!read.action?data.id={{d.id}}&menuId=${menuId}&todo=view">查看</a>--%>
    <%--    {{#  if(contain('修改')){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-normal" title="修改"--%>
    <%--       href="${modelCode}!read.action?data.id={{d.id}}&menuId=${menuId}&todo=edit">修改</a>--%>
    <%--    {{# } }}--%>
    <%--    {{#  if(contain('启用') && d.status === '0'){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-normal" title="启用" onclick="enable('{{d.id}}','${menuId}')">启用</a>--%>
    <%--    {{# } }}--%>
    <%--    {{#  if(contain('禁用') && d.status === '1'){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-danger" title="禁用" onclick="disable('{{d.id}}','${menuId}')">禁用</a>--%>
    <%--    {{# } }}--%>
        {{#  if(contain('删除')){ }}
        <a class="layui-btn layui-btn-sm layui-btn-danger" title="删除" onclick="del('{{d.id}}','${menuId}')">删除</a>
        {{# } }}
</script>

<%--列表头添加--%>
<script type="text/html" id="tb">
    <%--添加--%>
    <%--    {{#  if(contain('添加')){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-normal" title="添加"--%>
    <%--       href="${modelCode}!read.action?menuId=${menuId}&todo=edit">添加</a>--%>
    <%--    {{# } }}--%>
    <%--批量删除--%>
    <%--    {{#  if(contain('删除')){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-danger" title="批量删除" lay-event="delete">批量删除</a>--%>
    <%--    {{# } }}--%>
    <%--启用--%>
    <%--    {{#  if(contain('启用')){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-normal" title="批量启用" lay-event="enable">批量启用</a>--%>
    <%--    {{# } }}--%>
    <%--禁用--%>
    <%--    {{#  if(contain('禁用')){ }}--%>
    <%--    <a class="layui-btn layui-btn-sm layui-btn-danger" title="批量禁用" lay-event="disabled">批量禁用</a>--%>
    <%--    {{# } }}--%>
</script>


</html>




```