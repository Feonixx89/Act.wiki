
@section('content')

</div>
<div class="container">
    <table class="table table-striped">
    <thead>
      <tr>
        <th>ResourceID</th>
      </tr>
    </thead>
    <tbody>
      {{ dd($exchanges) }} 
    @foreach($exchanges as $exchange)
      
    @endforeach
    </tbody>
  </table>
  </div>
@endsection

