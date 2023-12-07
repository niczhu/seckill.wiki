
```xml
xxxx
```

```xml

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<%@ page language="java" pageEncoding="UTF-8"%>
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="tags" tagdir="/WEB-INF/tags"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt"%>
<html>
<head>
<jsp:include page="/WEB-INF/jsp/includePage/head.jsp"></jsp:include>
<script type="text/javascript" src="resource/mzty/js/mzty.js"></script>
<link rel="stylesheet" href="resource/mzty/css/mzty.css" type="text/css"></link>

<script type="text/javascript">
	var module = '<s:property value="MODEL_CODE" />';
	var strRight = '<s:property value="#request.opList" />';

	showMsg('${msg}');
</script>

</head>
<body>
	<div class="contaner">
		<div class="headDiv">
			<s:hidden id="menuId" name="menuId" value="%{#request.menuId}" />
			<s:hidden id="loadList" name="loadList" value="%{#request.loadList}" />
			<s:hidden id="logType" name="eqString_logType" value="%{#request.logType}" />
			<table id="selField" class="headtable" style="border-spacing:1px;"
				border="0" cellpadding="0" cellspacing="1" width="100%">
				<tr height="30">
					<td class="form_style_text" align="right" style="width:20%;">编码：</td>
					<td class="form_input" style="width:30%;"><s:textfield cssClass="easyui-validatebox" style="width:90%;" name="likeALL_code" /></td>
					<td class="form_style_text" align="right" style="width:20%;">名称：</td>
					<td class="form_input" style="width:30%;"><s:textfield cssClass="easyui-validatebox" style="width:90%;" name="likeALL_name" /></td>

				</tr>
				<tr height="30">
					<td class="form_style_text" align="right" style="width:20%;">状态：</td>
					<td class="form_input" style="width:30%;"><s:textfield cssClass="easyui-validatebox" style="width:90%;" name="likeALL_status" /></td>
					<td class="form_style_text" style="padding-right:10px;" align="center" valign="middle">&nbsp; 
						<input type="button" style="border: none;" class="search" onclick="searchList();" />
					</td>
                    
                    <td class="form_style_text" align="right" style="width:20%;">状态：</td>
                    <td class="form_input" style="width:30%;">
                        <s:select cssClass="easyui-validatebox" style="width:90%;" name="likeALL_status">
                            <s:option value="option1">选项1</s:option>
                            <s:option value="option2">选项2</s:option>
                            <!-- 添加更多选项 -->
                        </s:select>
                    </td>

				</tr>
				<tr>
					<td colspan="4"></td>
					<td class="form_style_text" style="padding-right:10px;">
						<input name="button" class="clear" style="border:none" id="button" onclick="clearSearch();" type="button" />
					</td>
				</tr>
			</table>
		</div>

		<div class="blankDiv"></div>
		<s:if test="#request.forSel != true">
			<div class="actionDiv">
				<s:if test="'添加' in #request.opList">
					<a onclick="top.showData(module + '!read.action?menuId=${menuId}&todo=edit')"><span class="add">添加</span> </a>
				</s:if>
				<s:if test="'删除' in #request.opList">
					<a onclick="del('删除', module + '!del.action','');"><span class="del">删除</span> </a>
				</s:if>
				
			</div>
		</s:if>
		
		
		<div class="bodyDiv">
			<table id="datagrid" class="easyui-datagrid" idField="defineId" fit="true" url="<s:property value="MODEL_CODE" />!list.action" loadMsg="加载中..." rownumbers="true">
				<!-- 操作按钮 -->
				<thead frozen="true">
					<tr>
						<th field="cb" width="5%" checkbox="true" align="center"></th>
						<s:if test="#request.forSel != true">
							<th field="op" width="80" align="center" formatter="setOP">操作</th>
						</s:if>
					</tr>
				</thead>
				<!-- 表头 -->
				<thead>
					<tr>
						<th field="defineId" hidden="true"></th>
						<th field="code" align="center" width="14%">编号</th>
						<th field="name" align="center" width="14%">名称</th>
						<th field="status" align="center" width="14%">状态</th>			
						<th field="desc" align="center" width="14%">备注</th>
						
					</tr>
				</thead>
			</table>
		</div>
		<!-- 分页 -->
		<div class="bottomDiv">
			<tags:mulpage queryfn="list" />
		</div>
	</div>
</body>
</html>

```