***
# **AJAX Implementation**
***
* **[Add new *Post* to *Stream*](#post)**
* **[Add friends into *Visiable to* dropdown list](#visible_to)**

***
* **<a id="post"></a>[New Post Stream](https://github.com/returnturn/200OK/wiki/AJAX/#post)**
    * Create a New Form which cotains data need to be send.
    * AJAX Body: Send a POST request, append new post card into stream if success, otherwise show the error message.
```
<script>
$(document).on('submit', '#post-form',function(e) {
    console.log("Form Sent");
    e.preventDefault(); 
    var file = document.querySelector('input[type=file]');
    var formData = new FormData();
    formData.append('title',$('#id_title').val().trim());
    formData.append('content',$('#id_content').val().trim());
    formData.append('visibility',$('#id_visibility').val().trim());
    formData.append('contentType',$('#id_contentType').val().trim());
    formData.append('unlisted',$('#id_unlisted').val().trim());
    formData.append('categories',$('#id_categories').val().trim());
    formData.append('visibleTo',$('#id_VisibleTo').val());
    formData.append('csrfmiddlewaretoken','{{ csrf_token }}');
    if (file.files[0]){
        image = file.files[0];
        formData.append('image',image);
    }
$.ajax({
        url:'.',
        type: 'POST',
        dataType: 'json',
        data:formData,
        processData: false,
        contentType: false,
        success: function(data) {
            let id = data['author']['id'];
            let host =data['author']['host'];
            let url = host +'accounts/author/profile/'+id.substring(id.lastIndexOf('/') + 1);
            let displayName = data['author']['displayName'];
            let title = data['title'];
            let origin = host + 'posts/' + data['id'];
            var html = `
            <div class="card" style="width:600px">
            <div class="card-body">
            <img src="https://avatars.dicebear.com/v2/jdenticon/${displayName}.svg" id="imgProfile" style="width: 50px; height: 50px ;border-radius:50%;"/>
            <a class="text-dark font-weight-bold" style="text-decoration: none; font-size: large; display: inline;" href="${url}">${displayName}</a>
            <br>
            <span id="timestamp">  Just now </span>
            <span class="badge badge-info">Local</span>
            <div class="card-title">
                <p style="font-size: larger;">${title}</p></p>
            </div>
            <a  class="" href="${origin}" style="font-size: small;" >Read More</a>
            </div>
            </div>
            `;
            $("#newposts").prepend(html);
            reset_form();

        },
        failure: function(data) {
            let error_message = 'Got an error dude' + data; 
            alert(error_message);
        },
        error: function(jqXHR, textStatus, errorThrown) {
            alert(textStatus + jqXHR.responseText);
        }
});
});

$('#cancel_btn').click(function(){
    var image_input = $('#id_image');
    image_input.replaceWith( image_input = image_input.clone( true ) );
    $('#blah').attr('style',"display: none;")
    reset_form();
}); 

function reset_form(){
                document.getElementById("post-form").reset();
    $("#id_visibility").val('PUBLIC');
    $("#id_visibility").selectpicker("refresh");

    $("#id_contentType").val('text/plain');
    $("#id_contentType").selectpicker("refresh");

    $("#id_unlisted").val('False');
    $("#id_unlisted").selectpicker("refresh");

    $("#id_VisibleTo").val('none');
    $("#id_VisibleTo").selectpicker("refresh");

};
</script>
```

***
* **<a id="visible_to"></a>[Visible_to friends list](https://github.com/returnturn/200OK/wiki/AJAX/#visible_to)**
    * Host & Url: The url where friends list stored
    * AJAX Body: Send a get request, add friend to **Visible To** dropdown list if success.
```
<script>
    let host = "{{ request.user.host }}"
    let url = host+'friends/'
    $( document ).ready(function() {
        $.ajax({
            url: url,
            type:'GET',
            dataType: "json",
            success: function(data) {
                let friends = data['friends'];
                for (let friend of friends){
                    let f_url = friend['url'];
                    let f_name = friend['displayName'];
                    let o =`
                        <option value="${f_url}">${f_name}</option>
                    `;
                    $("#id_VisibleTo").append(o);
                }
                $("#id_VisibleTo").selectpicker("refresh");
            }
        });
        
    });
</script>
```