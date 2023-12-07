```xml

<tr>
        <td class="blue_td" width="10%">状态：</td>
        <td class="input_td">
            <select>
                <option value="on" ${data.defineType == 'on' ? 'selected' : ''}>生效</option>
                <option value="off" ${data.defineType == 'off' ? 'selected' : ''}>失效</option>
            </select>
        </td>
        <td class="blue_td" width="10%">备注：</td>
        <td class="input_td">${data.defineRemark}</td>
    </tr>

```