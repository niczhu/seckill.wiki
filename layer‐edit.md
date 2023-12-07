<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<%@ page language="java" pageEncoding="UTF-8"%>
<%@ taglib prefix="tags" tagdir="/WEB-INF/tags"%>
<%@ taglib prefix="s" uri="/struts-tags"%>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<script type="text/javascript" src="resource/js/jquery.js"></script>
<script type="text/javascript" src="resource/js/jqueryEasyUI/jquery.easyui.js"></script>
<script type="text/javascript" src="resource/js/common/validate.js"></script>
<script type="text/javascript" src="resource/js/common/jquery.mask.js"></script>
<script type="text/javascript" src="resource/js/common/dialog.js"></script>
<script src="resource/js/My97DatePicker/WdatePicker.js" type="text/javascript"></script>
<link href="resource/js/jqueryEasyUI/themes/default/easyui.css" rel="stylesheet" type="text/css" />
<link href="resource/css/edit.css" rel="stylesheet" type="text/css" />

<script type="text/javascript">
	var module = '<s:property value="MODEL_CODE" />';
	var strRight = '<s:property value="#request.opList" />';
	
	function toList() {
        location.href='javascript:history.go(-1)' // 返回上一页，不刷新页面
	}
	
	function submitData(){
		$('form').submit();
	}
	
</script>
<tags:checkFrame />
</head>
<body>
	<div class="bodyDiv">
		<form id="mainForm" name="mainForm" method="post" success="toList()" action="<s:property value="MODEL_CODE" />!save.action">
			<s:hidden id="id" name="data.id"/>
			<s:hidden name="data.name"/>
	
			<table class="table_style" cellspacing="0" cellpadding="0" width="100%">
				<tr class="title">
					<td colspan="8"><a href="javascript:void(0)">&nbsp;&nbsp;基本信息（<span>*</span>表示必填）</a></td>
				</tr>
				<tr>
					<td class="blue_td" width="10%"><font style="color:red">*</font>编号：</td>
					<td class="input_td">
						<s:textfield cssClass="easyui-validatebox" style="width:100%;" validType="maxLength[100]" uirequired="true" id="sqrxm" name="data.code" />
					</td>
					<td class="blue_td" width="10%"><font style="color:red">*</font>名称：</td>
					<td class="input_td">
						<s:textfield cssClass="easyui-validatebox" style="width:100%;" validType="maxLength[300]" uirequired="true" id="idcode" name="data.name" />
					</td>
					
				</tr>
				<tr>
                    <td class="blue_td" width="10%">状态：</td>
                    <td class="input_td">
                        <s:select cssClass="easyui-validatebox" style="width:100%;" name="data.defineType">
                            <s:option value="on">生效</s:option>
                            <s:option value="off">失效</s:option>
                        </s:select>
                    </td>
					<td class="blue_td" width="10%">描述：</td>
					<td class="input_td">
						<s:textfield cssClass="easyui-validatebox" style="width:100%;" validType="maxLength[100]" uirequired="false" id="idcode" name="data.desc" />
					</td>
				</tr>
				
			</table>
		</form>
	</div>
	<!-- 按钮 -->
	<div class="bottomDiv">
		<input type="button" value="保存" class="buttonCss" onclick="submitData();" /> 
		<input type="button" value="返回" class="buttonCss" onclick="top.hideData();" />
	</div>
</body>
</html>