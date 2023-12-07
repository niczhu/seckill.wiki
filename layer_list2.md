```xml

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="tags" tagdir="/WEB-INF/tags"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt"%>
<html>
<head>
    <title></title>
    <%@ include file="/WEB-INF/jsp/common/layui_head.jsp"%>
 
    <script type="text/javascript">
        var right = [];
        <c:forEach items="${opList}" var="item">
            right.push('${item}');
        </c:forEach>
        function contain(privilege){
            var contain = false;
            right.forEach(function(item){
                if(item==privilege){
                    contain = true;
                    return;
                }
            });
            return contain;
        }
        
        var tableInstance;
        layui.use(['table','form','laydate'], function(){
            var table = layui.table;
            var form = layui.form;
            var laydate = layui.laydate;
            //执行一个laydate实例
            laydate.render({
                elem: '#rw-date-s' //指定元素
            });
            laydate.render({
                elem: '#rw-date-e' //指定元素
            });
            // ajax请求初始表格分页列表数据；
            tableInstance = table.render({
                elem: '#list',
                url: '${ctx}/${MODEL_CODE}!pageLayerJson.action',
                loading: true,
                where:{
                    spjg:'1',
                    ui:'layui'
                },
                page : true,
                limits : [10, 20, 50, 100, 300, 500, 1000 ],
                limit :10
                ,cols: [[
                    
                    {type:'numbers', width:80,align:'center',title:"序号"},
                    {field:"name", align:'center',title:"层级名称"},
                    {field:"code", align:'center',title:"编码"},
                    {field:"status", align:'center',title:"状态",templet:function(d){
                        if(d.status=="ON"){
                            return "<p style='color:green'>生效</p>";
                        }else if(d.status=="OFF"){
                            return "<p style='color:red'>失效</p>";
                        }else{
                            return "未知";
                        }
                    }},
                    {field:"modifiedTime",align:'center',title:"最后修改"},

                    <s:if test="#request.forSel != true">
                        {field:"op", width:380,align:'center',title:"操作",templet:'#op'},
                    </s:if>

                    {field:"id",hide:true}
                        
                ]],
                request : {
                    pageName : 'pageCurrent', //页码的参数名称，默认：page
                    limitName : 'pageSize' //每页数据量的参数名，默认：limit
                },
                parseData: function(res){ //res 即为原始返回的数据
                    return {
                        "code": '0', //解析接口状态
                        "msg": res.message, //解析提示文本
                        "count": res.totalProperty, //解析数据长度
                        "data": res.rows //解析数据列表
                    };
                }
            });
            //监听提交
            form.on('submit(search)', function(data){
                //layer.msg(JSON.stringify(data.field));
                tableInstance.reload({
                    where :  data.field,
                    page:{
                        curr:1
                    }
                });
                return false;
            });
            
        });
        
      	//删除
        function del(layerId){
        	layer.confirm('确定删除？',{icon:3, title:'提示信息', offset: '35%'},function(index){
        		$.ajax({
                    type:"POST",
                    url:"${ctx}/${MODEL_CODE}!del.action",
                    data : {'params.id':layerId},
                    dataType: "json",
                    success:function(data){
                    	layer.msg(data.message,{time:1000},function () {
                    		layer.close(index);
                            // tableInstance.reload({
                            //     where : $.extend(data.field,{"start":1})
                            // });
                            $("#search").click();
                        });
                    }
                });
            });
        }
    </script>

    <script type="text/html" id="op">
		<a onClick="del('{{d.id}}');" href="javascript:void(0);" class="layui-btn layui-btn-xs layui-btn-danger" title="删除"><i class="layui-icon layui-icon-delete"></i>删除</a>
		<a href="${ctx}/${MODEL_CODE}!readLayer.action?params.id={{d.id}}&todo=edit" class="layui-btn layui-btn-xs layui-btn-normal" title="修改详情"><i class="layui-icon layui-icon-edit"></i>修改</a>
    </script>

</head>

<div class="layui-main-area">
    <form class="layui-form" action="">
        <input type="hidden" id="menuId" name="menuId" value="${menuId}">
        <input type="hidden" name="ui" value="layui">
   
        <div class="search ywgl_03_search">
            <div class="layui-row layui-col-space30">
                <div class="layui-col-md6">
                    <label class="layui-form-label">层级名称：</label>
                    <div class="layui-input-block">
                        <input type="text" class="layui-input" name="params.name">
                    </div>
                </div>
                <div class="layui-col-md6">
                    <label class="layui-form-label">状态：</label>
                    <div class="layui-input-block">
                        <select name="params.status">
                        	<option value="">全部</option>
                            <option value="ON">生效</option>
                            <option value="OFF">失效</option>
                        </select>
                    </div>
                </div>
            </div>

            <div class="layui-inline" style="margin-left: 160px; margin-top: 10px;">
                <button id="search" class="layui-btn my-btn-red" lay-submit lay-filter="search"><i class="layui-icon layui-icon-search"></i>搜索</button><button class="layui-btn my-btn-gray" id="clear"><i class="layui-icon layui-icon-refresh-1"></i>清除</button>
                <a href="${ctx}/${MODEL_CODE}!readLayer.action?todo=edit&params.fair_id=${fair_id}" class="layui-btn layui-btn-warm"><i class="layui-icon layui-icon-add-1"></i>添加</a>
            </div>

        </div>

        <table class="layui-table" lay-skin="line" id="list">

        </table>
    </form>
</div>
</body>
</html>



```